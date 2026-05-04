# Research Log

Daily pre-market research entries will be appended here.
Format each entry:

## YYYY-MM-DD — Pre-market Research

### Account
- Equity: $X
- Cash: $X
- Buying power: $X
- Daytrade count: N

### Market Context
- WTI / Brent:
- S&P 500 futures:
- VIX:
- Today's catalysts:
- Earnings before open:
- Economic calendar:
- Sector momentum:

### Trade Ideas
1. TICKER — catalyst, entry $X, stop $X, target $X, R:R X:1
2. ...

### Risk Factors
- ...

### Decision
TRADE or HOLD (default HOLD if no edge)

## 2026-05-04 — Pre-market Research

### Account
- Alpaca + Perplexity hosts blocked by sandbox allowlist (HTTP 403); used baseline from TRADE-LOG Day 0 and WebSearch fallback
- Equity: $10,000.00 (baseline, unverified)
- Cash: $10,000.00 (100%)
- Buying power: ~$10,000 (cash account assumption)
- Daytrade count: 0
- Open positions: none
- Open orders: none

### Market Context
- WTI: ~$105 / Brent: ~$111-116 — elevated on US-Iran tensions, Strait of Hormuz disruption since Feb; Iran reportedly floated a proposal late last week, oil softening
- S&P 500 futures (ES): ~7,258 +0.20% pre-mkt; SPX closed Fri 5/1 at 7,230.12 (record)
- VIX: ~16.78 — low, complacent regime
- Today's catalysts: PLTR Q1 AMC (options imply ~10.5% move), Vertex + Tyson also report; ISM Services PMI later this week; Iran-peace headlines remain a tape-mover
- Earnings before open: Tyson Foods (TSN); PLTR + VRTX after close
- Economic calendar (week): ISM Services PMI, JOLTS, ADP, NFP Friday — no CPI/PPI/FOMC this week
- Sector momentum YTD: Energy +22.7%, Materials +16.3%, Industrials +14.3%, Healthcare strong; LAGGING: Tech, Communications, Consumer Discretionary, Financials

### Trade Ideas
1. XLE — Energy sector ETF, leader YTD +22%, hedge to sticky inflation + Iran risk premium. Entry ~mkt on pullback, stop -8%, target +16%, R:R 2:1
2. XLB — Materials breaking 14-mo cup-and-handle, leading quadrant. Entry on confirmation above recent high, stop -8%, target +16%, R:R 2:1
3. XLI — Industrials cyclical strength. Entry on dip to 20DMA, stop -7%, target +14%, R:R 2:1
4. AVOID PLTR earnings binary tonight — 10.5% implied swing violates risk discipline

### Risk Factors
- Sandbox blocks Alpaca + Perplexity — cannot place trades or pull live state this session
- VIX too low → vol expansion risk; SPX at ATH
- Iran headlines: peace deal would crater oil/energy bid; escalation spikes broader risk-off
- PLTR earnings tonight could move AI/data names sympathetically tomorrow

### Decision
HOLD — Day 0 baseline, no live account access this session, no positions to manage, no edge worth chasing into ATHs without execution capability. Queue Energy/Materials/Industrials ideas for market-open workflow when execution path is restored.

### Workflow Notes
- Used WebSearch fallback (Perplexity returned 403 "Host not in allowlist")
- Alpaca paper-api host also blocked — execution layer must be re-enabled before any trade workflow

