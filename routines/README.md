# Cloud Routine Prompts

Paste each file verbatim into its respective Claude Code cloud routine. Do not paraphrase.
The env-var check block and the commit-and-push step are load-bearing.

| File | Cron (America/Chicago) | Purpose |
|------|------------------------|---------|
| pre-market.md | `0 6 * * 1-5` | Research catalysts |
| market-open.md | `30 8 * * 1-5` | Execute trades |
| midday.md | `0 12 * * 1-5` | Scan / cut / tighten |
| daily-summary.md | `0 15 * * 1-5` | EOD snapshot |
| weekly-review.md | `0 16 * * 5` | Weekly review |

## One-time prerequisites before creating routines

1. Install the Claude GitHub App on this repo (least privilege).
2. Enable **"Allow unrestricted branch pushes"** in the routine's environment settings.
3. Set all env vars on the routine — NOT in a .env file.
