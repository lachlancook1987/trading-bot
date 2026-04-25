# Trading Bot

Autonomous swing trading agent built on Claude Code. Runs on a daily cron schedule via Claude Code cloud routines.

## Quick Start

1. Copy `env.template` to `.env` and fill in credentials.
2. Open this repo in Claude Code.
3. Run `/portfolio` to verify Alpaca connectivity.

## Local Commands

| Command | Description |
|---------|-------------|
| `/portfolio` | Read-only account/positions snapshot |
| `/trade SYMBOL SHARES buy\|sell` | Manual trade with rule validation |
| `/pre-market` | Run pre-market research manually |
| `/market-open` | Run market-open execution manually |
| `/midday` | Run midday scan manually |
| `/daily-summary` | Run daily summary manually |
| `/weekly-review` | Run weekly review manually |

## Cloud Routines (Production)

Five cron jobs fire each weekday (America/Chicago):

| Routine | Schedule | Purpose |
|---------|----------|---------|
| pre-market | `0 6 * * 1-5` | Research catalysts, write trade ideas |
| market-open | `30 8 * * 1-5` | Execute planned trades, set stops |
| midday | `0 12 * * 1-5` | Scan positions, cut losers, tighten stops |
| daily-summary | `0 15 * * 1-5` | EOD snapshot + ClickUp notification |
| weekly-review | `0 16 * * 5` | Weekly stats, grading, strategy updates |

## Setup Prerequisites

- Alpaca account (paper or live)
- Perplexity API key
- ClickUp account with a Chat channel
- Claude Code cloud routines access
- Claude GitHub App installed on this repo

See the setup guide for full instructions.
