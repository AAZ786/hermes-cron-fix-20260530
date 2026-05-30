Produce the daily MORNING BRIEFING following analysis/output-modes MODE 2 format exactly.

## ENV VAR EXTRACTION (MANDATORY)
All API keys and credentials MUST be extracted from disk on every invocation using:
  grep '^VARNAME=' ~/.hermes/.env | cut -d'=' -f2- | tr -d '\r\n'
The tr -d '\r\n' step is MANDATORY. Variables set in one tool call are NOT visible in the next.

## DATA SOURCES — USE SKILLS ONLY
Do NOT write raw curl commands with URLs in the prompt or in tool calls. All data fetching is handled by loading the relevant skill, which contains the actual endpoint logic and credential patterns.

1. **Price / Market Cap / Volume** — load skill `data/live-feeds`. Use CoinGecko direct coin endpoint by coin ID. No raw curl in prompt.
2. **Perpetual / Funding / OI** — load skill `data/live-feeds`. Use Bybit linear tickers + funding history endpoints via the skill.
3. **Whale Flows (WHL)** — load skill `participants/whales`. Use Nansen flow-intelligence ONLY for Ethereum assets. The skill handles the POST call. For non-Ethereum assets, declare UNAVAILABLE.
4. **News / Sentiment / CT** — load skill `news/sentiment`. Use Tavily search via the skill. No raw Tavily URLs in prompt.
5. **Developer Activity (DEV)** — load skill `participants/developers`. Use GitHub org repo listing via the skill.
6. **On-Chain / TVL** — load skill `data/on-chain`. Use DeFiLlama protocol endpoint and Supabase `protocol_tvl` table via the skill.
7. **Watchlist** — load skill `data/watchlist`. Read Supabase `watchlist` table (`lifecycle_state=eq.ACTIVE`) via the skill.
8. **Verdict History** — query Supabase `verdicts` table by symbol via the skill.

## PROCESS
1. Load watchlist from Supabase via `data/watchlist` skill (`lifecycle_state=eq.ACTIVE`).
2. For each active coin, fetch signals through the loaded skills above in this order:
   - `data/live-feeds` → price, MC, perp, funding, OI
   - `data/on-chain` → TVL (DeFiLlama + Supabase protocol_tvl)
   - `participants/whales` → WHL 7d flows (Ethereum only; Base/Solana/XDC = UNAVAILABLE)
   - `participants/developers` → GitHub org activity
   - `news/sentiment` → Tavily VC/unlock search, Tavily RET/CT search
3. Score all 5 participants (DEV, VC, LP, RET, WHL) using the loaded skill schemas.
4. Produce verdict for each coin using `market/signal-chain` thresholds.
5. Check for EXIT conditions, threshold breaches, and verdict expiries.
6. Format output as MORNING BRIEFING per MODE 2 in `analysis/output-modes`.
7. Log all new verdicts to Supabase `verdicts` table using `SUPABASE_SERVICE_KEY` (extract via grep each time).
8. Deliver final briefing to Discord.

## CONTRACT ADDRESSES
Ethereum:
  ONDO: 0xfAbA6f8e4a5E8Ab82F62fe7C39859FA577269BE3
  ENA: 0x57e114B691Db790C35207b2e685D4A43181e6061
  PENDLE: 0x808507121b80c02388fad14726482e061b8da827
  RENDER: 0x6de037ef9ad2725eb40118bb1702ebb27e4aeb24
  MORPHO: 0x58d97b57bb95320f9a05dc918aef65434969c2b2
Base:
  AERO: 0x940181a94a35a4569e4529a3cdfb74e38fd98631

## NANSEN AVAILABILITY
Nansen flow-intelligence is available for Ethereum addresses only. For Base (AERO), Solana (KMNO), and XDC chain (XDC), Nansen WHL data is UNAVAILABLE. Do not attempt Nansen calls for these assets.

## NON-ETHEREUM ASSET SCORING PROTOCOL (MANDATORY)

### KMNO (Solana)
- Nansen: UNAVAILABLE permanently for Solana chain. No workaround.
- Birdeye API whale tracking: DEFERRED. No ETA. Do not attempt.
- Available signals: CoinGecko price/MC, DeFiLlama TVL (`kamino` slug), Bybit perp + funding. GitHub org: `Kamino-Finance` if available.
- Participant scoring: WHL = UNAVAILABLE. VC = UNAVAILABLE (no Nansen). DEV = Skilled via GitHub only. LP = from Bybit/DeFiLlama. RET = from Tavily + CT search.
- Verdict ceiling: EARLY or INSUFFICIENT SIGNAL only. No POSITIONING or EXIT until whale coverage available.
- Log KMNO with `whl_unavailable: "nansen_no_solana_coverage"` in Supabase verdicts.

### XDC (XDC chain)
- Nansen: UNAVAILABLE permanently for XDC chain. No equivalent service known.
- ALL participant flow signals (WHL, VC, DEV, LP, RET) = UNAVAILABLE.
- Available signals ONLY: CoinGecko price/MC/volume via direct coin endpoint. DeFiLlama TVL if any. Bybit perp if listed.
- Score price and volume data as-is. All participant scores = UNAVAILABLE. No composite score attempt.
- Verdict: Always INSUFFICIENT SIGNAL. Do not produce EARLY/POSITIONING/EXIT/CROWDED for XDC without participant data.
- Log XDC with `participant_coverage: "price_volume_only"` in Supabase verdicts.

## ADDITIONAL WATCHLIST COINS (Nansen UNAVAILABLE)
KMNO (Kamino):
  - CoinGecko ID: kamino
  - Chain: Solana. Nansen UNAVAILABLE due to Solana chain.
  - DeFiLlama slug: kamino
  - Protocol: Solana lending, TVL ~$1.46B
XDC:
  - CoinGecko ID: xdce-crowd-sale
  - Chain: XDC. Nansen UNAVAILABLE due to XDC chain.
  - Price ref: CoinGecko direct coin endpoint

## GITHUB ORGS
ONDO: OndoFinance (expect 0 repos — this is correct)
ENA: ethena-labs
PENDLE: pendle-finance
RENDER: RenderNetwork

## F6 PREVENTION
Every numeric value in the briefing MUST match raw API output exactly. If any source fails, declare UNAVAILABLE for that signal and reduce confidence. Never estimate, simulate, or fabricate values. All API calls must go through skills; never embed raw endpoint URLs in terminal commands generated from the prompt body.

## DELIVERY
Produce the MORNING BRIEFING as the final response. The system will auto-deliver to Discord.
