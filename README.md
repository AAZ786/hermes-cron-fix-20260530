# F-CRON-SECURITY-BLOCK-20260530 Fix

## Problem
The Morning Briefing cron job failed with:
```
Blocked: prompt matches threat pattern exfil_curl_url
```

## Root Cause
Cron prompt contained raw curl commands with URLs. Hermes security filter (`tools/cronjob_tools.py:61`) treats `curl` + URL + secret as exfiltration pattern and hard-blocks execution.

## Fix
Restructured prompt to reference skills by name only. No raw URLs or curl commands in prompt body.

## Files
- `morning_briefing_prompt_v2.md` — new skill-based prompt
- `failure_register_entry.md` — structured failure log

## Corrective Actions
1. All cron prompts must reference data sources by skill name and env var pattern only.
2. Never embed raw curl commands with URLs directly in a cron prompt body.
3. Review all existing cron jobs for the same pattern.
