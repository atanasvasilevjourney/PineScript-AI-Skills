# pinescript-quant-development

A Claude Code skill for **professional PineScript strategy development** with full quant best practices.

## What it covers

- **Script structure** — version declarations, grouped inputs with tooltips, symbol/timeframe validation, preset profiles
- **No-repainting** — `barstate.isconfirmed` gating, `close[1]` rule, session detection via `time()`, consecutive candle confirmation
- **Entry conditions** — multi-filter patterns (ADX, EMA, candle anatomy, spread, session, news lockout)
- **SL/TP** — multi-mode functions (ATR, Range %, Fixed Points, R:R), trailing stop
- **Position sizing** — Fixed USD risk, Fixed Contracts, Percentage of equity
- **Prop firm guards** — daily loss guard, session trade counter, pending order auto-cancel, news blocks
- **Visualization** — non-repainting signal arrows, SL/TP plots, OR boxes, risk/reward box arrays (30-day history), performance + live dashboard tables
- **Alerts** — `alertcondition()`, dynamic `alert()` with price levels
- **Optimization** — `var` declarations, `barstate.islast` gating, array cleanup patterns

## Install

```bash
npx skillfish add atanasvasilevjourney/pinescript-quant-development
```

## Trigger phrases

- "write a PineScript strategy for..."
- "add no-repainting to my indicator"
- "create a prop firm safe strategy"
- "add a performance dashboard table"
- "fix repainting in my script"

## Source

Built from 8 real production PineScript strategies: ORB variants (MNQ/Gold), No-Wick V4 (prop-firm), NQ Friday Breakout — all traded on funded accounts.
