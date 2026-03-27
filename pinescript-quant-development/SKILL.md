---
name: pinescript-quant-development
description: Use when writing, reviewing, or debugging PineScript strategies or indicators — script structure, no-repainting rules, entry/exit conditions, SL/TP, position sizing, prop firm guards, visualization, alerts, and performance optimization
---

# PineScript Quant Development — Best Practices

## Overview

Professional PineScript strategies are deterministic, non-repainting, and prop-firm safe. Every script follows a strict pattern: validated inputs → session/bar state detection → multi-filter entry conditions → ATR-based risk management → daily guards → clean visualization.

---

## 1. Script Structure

### Version & Strategy Declaration

```pine
//@version=5
strategy("Strategy Name", overlay=true,
         initial_capital=100000,
         default_qty_type=strategy.fixed,
         default_qty_value=1,
         commission_type=strategy.commission.cash_per_contract,
         commission_value=0.0,
         calc_on_every_tick=false,
         max_boxes_count=500)
```

**v6 with commission:**
```pine
//@version=6
strategy("Gold ORB", overlay=true, initial_capital=10000,
         default_qty_type=strategy.fixed, default_qty_value=1,
         commission_type=strategy.commission.percent, commission_value=0.1)
```

### Input Organization — Always Use Groups + Tooltips

```pine
// ── Session ──────────────────────────────────────────
tradingSession  = input.session("0930-1600", "Trading Session", group="⏰ Session", tooltip="ET timezone. Default: RTH 9:30-16:00")
enableNewsLock  = input.bool(true, "Enable News Lockout", group="⏰ Session")
newsLockout     = input.session("0829-0831", "News Lockout Window", group="⏰ Session")

// ── Entry Settings ───────────────────────────────────
entryType       = input.string("Limit", "Entry Type", options=["Limit","Market"], group="📈 Entry Settings")
limitDistance   = input.float(2.5, "Limit Order Distance (pts)", minval=0.25, step=0.25, group="📈 Entry Settings")
cancelAfterBars = input.int(3, "Cancel Pending After (bars)", minval=1, group="📈 Entry Settings")

// ── Risk Management ──────────────────────────────────
atrLength       = input.int(14, "ATR Length", minval=1, group="💰 Risk Management")
atrMultiplier   = input.float(1.5, "ATR SL Multiplier", minval=0.5, step=0.1, group="💰 Risk Management")
tpMultiplier    = input.float(2.0, "TP Multiplier (R:R)", minval=0.5, step=0.5, group="💰 Risk Management")
riskType        = input.string("Fixed USD", "Risk Type", options=["Fixed USD","Fixed Contracts","Percentage"], group="💰 Risk Management")
riskValue       = input.float(200.0, "Risk Amount", minval=1.0, group="💰 Risk Management")

// ── Prop Firm Guards ─────────────────────────────────
enableDailyGuard = input.bool(true, "Enable Daily Loss Guard", group="🛡️ Prop Firm Guards")
dailyLossLimit  = input.float(500.0, "Daily Loss Limit (USD)", minval=1.0, group="🛡️ Prop Firm Guards")
maxTradesDay    = input.int(3, "Max Trades Per Session", minval=1, group="🛡️ Prop Firm Guards")

// ── Filters ──────────────────────────────────────────
enableADX       = input.bool(true, "Enable ADX Filter", group="🔍 Filters")
adxLength       = input.int(16, "ADX Length", minval=1, group="🔍 Filters")
adxMin          = input.float(17.0, "ADX Minimum", minval=1.0, group="🔍 Filters")
```

### Symbol & Timeframe Validation

```pine
// Enforce correct instrument
if syminfo.ticker != "MNQ1!"
    runtime.error("This strategy is designed for MNQ1! only.")
if timeframe.period != "15"
    runtime.error("This strategy requires the 15-minute timeframe.")
```

### Preset Profiles Pattern

```pine
preset = input.string("Balanced", "Strategy Preset",
         options=["Conservative","Balanced","Aggressive"],
         group="📊 Preset", tooltip="Conservative = safest for funded accounts")

presetADXMin   = preset == "Conservative" ? 20.0 : preset == "Balanced" ? 17.0 : 15.0
presetMaxTrades = preset == "Conservative" ? 2    : preset == "Balanced" ? 3    : 4
presetSLMult   = preset == "Conservative" ? 2.0  : preset == "Balanced" ? 1.5  : 1.2
```

---

## 2. No-Repainting Rules

### The Golden Rule

```pine
// ✓ CORRECT — always reference CLOSED bar
barConfirmed = barstate.isconfirmed
close1 = close[1]  // Previous confirmed close

// ✗ WRONG — bar[0] is still forming, will repaint
if close > someLevel  // Repaints on bar 0
```

### Entry Gated by barstate.isconfirmed

```pine
barConfirmed = barstate.isconfirmed

allowLong  = barConfirmed and isInSession and tradingAllowed and
             canEnterMore and longSignal and not dailyLocked and noOpenPosition
allowShort = barConfirmed and isInSession and tradingAllowed and
             canEnterMore and shortSignal and not dailyLocked and noOpenPosition

if allowLong
    strategy.entry("Long", strategy.long, qty=lots)
```

### Session Detection (Non-Repainting)

```pine
// time() returns na if not in session — deterministic, no repainting
isInSession   = not na(time(timeframe.period, tradingSession, "America/New_York"))
isNewsLockout = enableNewsLock and not na(time(timeframe.period, newsLockout, "America/New_York"))
isTimeExit    = not na(time(timeframe.period, "1600-1601", "America/New_York"))

// Session boundary detection using [1] lag
sessionStart = isInSession and not isInSession[1]
sessionEnd   = not isInSession and isInSession[1]
newDay       = ta.change(dayofmonth)
newFill      = strategy.position_size != 0 and strategy.position_size[1] == 0
positionClosed = strategy.position_size == 0 and strategy.position_size[1] != 0
```

### Consecutive Candle Confirmation

```pine
var int bullishCount = 0
var int bearishCount = 0

if isInSession
    if close > resistanceLevel
        bullishCount += 1
        bearishCount := 0
    else if close < supportLevel
        bearishCount += 1
        bullishCount := 0
    else
        bullishCount := 0
        bearishCount := 0

// Require N confirmed closes above level before entry
longBreakout  = bullishCount >= breakoutCandles
shortBreakout = bearishCount >= breakoutCandles
```

---

## 3. Entry / Exit Conditions

### Multi-Filter Entry Pattern

All filters must pass. Use early exit logic:

```pine
noOpenPosition = strategy.position_size == 0
canEnterMore   = tradesThisSession < presetMaxTrades
tradingAllowed = not dailyLocked

// Signal definitions
isBullishCandle = close > open and lowerWickPct <= wickThreshold and bodySize >= minBody
isBearishCandle = close < open and upperWickPct <= wickThreshold and bodySize >= minBody
adxOK          = not enableADX or adxValue >= adxMin
emaOK_long     = not enableEMA or close > ema
emaOK_short    = not enableEMA or close < ema

// Combined — ALL must pass
allowLong  = barConfirmed and isInSession and tradingAllowed and canEnterMore and
             isBullishCandle and adxOK and emaOK_long and not isNewsLockout and noOpenPosition
allowShort = barConfirmed and isInSession and tradingAllowed and canEnterMore and
             isBearishCandle and adxOK and emaOK_short and not isNewsLockout and noOpenPosition
```

### Candle Anatomy Calculations

```pine
bodySize     = math.abs(close - open)
totalSize    = high - low
upperWick    = high - math.max(open, close)
lowerWick    = math.min(open, close) - low
upperWickPct = totalSize != 0 ? upperWick / totalSize : 0
lowerWickPct = totalSize != 0 ? lowerWick / totalSize : 0
```

### ORB / Range Capture Pattern

```pine
var float orHigh = na
var float orLow  = na
var bool  orDone = false

// Build opening range (e.g. first 15min)
if isInORWindow and not orDone
    orHigh := na(orHigh) ? high : math.max(orHigh, high)
    orLow  := na(orLow)  ? low  : math.min(orLow,  low)

// Mark complete when OR window ends
if not isInORWindow and isInORWindow[1]
    orDone := true

// Reset daily
if newDay
    orHigh := na
    orLow  := na
    orDone := false
```

### Exit Conditions

```pine
// Time exit
if isTimeExit and barConfirmed and strategy.position_size != 0
    strategy.close_all(comment="Time Exit 16:00")

// Max bars exit
if barConfirmed and strategy.opentrades > 0
    barsHeld = bar_index - strategy.opentrades.entry_bar_index(0)
    if barsHeld >= maxBarsInTrade
        strategy.close_all(comment="Max Bars")

// Daily guard exit
if dailyLocked and strategy.position_size != 0
    strategy.close_all(comment="Daily Loss Guard")
    strategy.cancel_all()
```

---

## 4. SL / TP Definition

### SL/TP Functions (Multi-Mode)

```pine
// Stop loss — select mode via input
getSL(entryPrice, isLong, mode, val, rangeSize, atrVal, orHigh, orLow) =>
    switch mode
        "ATR"           => isLong ? entryPrice - atrVal * val : entryPrice + atrVal * val
        "Range %"       => isLong ? entryPrice - rangeSize * val / 100 : entryPrice + rangeSize * val / 100
        "Fixed Points"  => isLong ? entryPrice - val : entryPrice + val
        "Fixed %"       => isLong ? entryPrice * (1 - val/100) : entryPrice * (1 + val/100)
        "Opposite Range"=> isLong ? orLow : orHigh
        => isLong ? entryPrice - atrVal * 1.5 : entryPrice + atrVal * 1.5

// Take profit — risk:reward based
getTP(entryPrice, slPrice, isLong, mode, val, rangeSize, atrVal) =>
    risk = math.abs(entryPrice - slPrice)
    switch mode
        "Risk:Reward"   => isLong ? entryPrice + risk * val : entryPrice - risk * val
        "ATR"           => isLong ? entryPrice + atrVal * val : entryPrice - atrVal * val
        "Fixed Points"  => isLong ? entryPrice + val : entryPrice - val
        "Fixed %"       => isLong ? entryPrice * (1 + val/100) : entryPrice * (1 - val/100)
        => isLong ? entryPrice + risk * 2.0 : entryPrice - risk * 2.0
```

### ATR-Based SL/TP (Standard)

```pine
atr     = ta.atr(atrLength)
slPts   = atr * atrMultiplier
tpPts   = slPts * tpMultiplier

// Market entry
if allowLong
    strategy.entry("Long", strategy.long, qty=lots)
    strategy.exit("Long Exit", "Long", stop=close - slPts, limit=close + tpPts)

// Limit entry
if allowLong and entryType == "Limit"
    limitPrice = close - limitDistance
    strategy.entry("Long", strategy.long, limit=limitPrice, qty=lots)
    strategy.exit("Long Exit", "Long", stop=limitPrice - slPts, limit=limitPrice + tpPts)
```

### Trailing Stop

```pine
strategy.exit("Long Exit", "Long",
    stop        = stopLoss,
    limit       = takeProfit,
    trail_price = high - activateTrailPts * syminfo.mintick,
    trail_points = math.round((entryPrice - stopLoss) / syminfo.mintick),
    trail_offset = trailBuffer)
```

---

## 5. Position Sizing

```pine
calcLots(slPrice) =>
    slDist = math.abs(close - slPrice)
    lots   = switch riskType
        "Percentage"     => (strategy.equity * (riskValue / 100)) / slDist
        "Fixed USD"      => riskValue / slDist
        "Fixed Contracts"=> riskValue
    math.max(0.01, lots)
```

---

## 6. Prop Firm Guards

### Daily Loss Guard

```pine
var float dailyStart  = na
var bool  dailyLocked = false

if na(dailyStart)
    dailyStart := strategy.equity
if newDay
    dailyStart := strategy.equity
    dailyLocked := false

dailyPnL = strategy.equity - dailyStart
if enableDailyGuard and dailyPnL <= -dailyLossLimit
    dailyLocked := true
```

### Session Trade Counter

```pine
var int tradesThisSession = 0

if sessionStart or sessionEnd
    tradesThisSession := 0

if newFill
    tradesThisSession += 1

canEnterMore = tradesThisSession < presetMaxTrades
```

### Pending Order Auto-Cancel

```pine
var float pendingLong  = na
var int   pendingBars  = 0

if allowLong and entryType == "Limit"
    pendingLong := close - limitDistance
    pendingBars := 0
    strategy.entry("Long", strategy.long, limit=pendingLong, qty=calcLots(pendingLong - slPts))

if not na(pendingLong)
    pendingBars += 1
    if pendingBars >= cancelAfterBars
        strategy.cancel("Long")
        pendingLong := na
        pendingBars := 0
```

### Session Block + News Block

```pine
isInSession   = not na(time(timeframe.period, tradingSession, "America/New_York"))
isNewsLockout = enableNewsLock and not na(time(timeframe.period, newsLockout, "America/New_York"))

// Block entries during lockout
if isNewsLockout
    strategy.cancel_all()
```

---

## 7. Visualization

### Non-Repainting Signals

```pine
// Use position state change — not raw signal
longEntry  = strategy.position_size > 0  and strategy.position_size[1] == 0
shortEntry = strategy.position_size < 0  and strategy.position_size[1] == 0
exitSignal = strategy.position_size == 0 and strategy.position_size[1] != 0

plotshape(longEntry,  "Long",  shape.arrowup,   location.belowbar, color.green, size=size.normal)
plotshape(shortEntry, "Short", shape.arrowdown,  location.abovebar, color.red,   size=size.normal)
plotshape(exitSignal, "Exit",  shape.xcross,     location.abovebar, color.gray,  size=size.small)
```

### SL/TP Level Plots

```pine
isLong  = strategy.position_size > 0
isShort = strategy.position_size < 0
ref     = strategy.position_avg_price

visualSL = isLong ? ref - slPts : isShort ? ref + slPts : na
visualTP = isLong ? ref + tpPts : isShort ? ref - tpPts : na

plot(visualSL, "SL", color.red,   style=plot.style_linebr, linewidth=2)
plot(visualTP, "TP", color.green, style=plot.style_linebr, linewidth=2)
```

### Session & State Background Colors

```pine
bgcolor(isInSession   ? color.new(color.blue,   95) : na, title="Session")
bgcolor(isNewsLockout ? color.new(color.orange,  90) : na, title="News Block")
bgcolor(dailyLocked   ? color.new(color.red,     90) : na, title="Daily Lock")
```

### OR / Range Box

```pine
// Draw box when OR completes
if orDone and not orDone[1]
    endTime = timestamp("America/New_York", year, month, dayofmonth, 16, 30)
    box.new(orStartTime, orHigh, endTime, orLow,
            border_color=color.blue, bgcolor=color.new(color.blue, 90), xloc=xloc.bar_time)
    line.new(orStartTime, orHigh, endTime, orHigh, color=color.red,   xloc=xloc.bar_time)
    line.new(orStartTime, orLow,  endTime, orLow,  color=color.green, xloc=xloc.bar_time)
```

### Risk/Reward Box Array (Persistent 30-Day History)

```pine
var array<line> entryLines  = array.new<line>()
var array<box>  riskBoxes   = array.new<box>()
var array<box>  rewardBoxes = array.new<box>()
int MAX_DAYS = 30

if longEntry
    ep = strategy.position_avg_price
    sl = ep - slPts
    tp = ep + tpPts

    array.push(entryLines,  line.new(bar_index, ep, bar_index + 50, ep, color=color.white, width=2))
    array.push(riskBoxes,   box.new(bar_index, ep, bar_index + 50, sl, bgcolor=color.new(color.red,   85), border_color=na))
    array.push(rewardBoxes, box.new(bar_index, ep, bar_index + 50, tp, bgcolor=color.new(color.green, 85), border_color=na))

    // Cleanup old objects
    if array.size(entryLines) > MAX_DAYS
        line.delete(array.shift(entryLines))
        box.delete(array.shift(riskBoxes))
        box.delete(array.shift(rewardBoxes))

// Extend active boxes while in trade
if strategy.position_size != 0 and array.size(entryLines) > 0
    ext = bar_index + 10
    line.set_x2(array.last(entryLines),  ext)
    box.set_right(array.last(riskBoxes),   ext)
    box.set_right(array.last(rewardBoxes), ext)
```

### Performance Dashboard Table

```pine
var table stats = table.new(position.top_right, 2, 10,
                            border_width=1, border_color=color.gray,
                            frame_width=2, frame_color=color.gray)

if barstate.islastconfirmedhistory
    winRate  = strategy.closedtrades > 0 ? strategy.wintrades / strategy.closedtrades * 100 : 0
    maxDDPct = strategy.initial_capital != 0 ? strategy.max_drawdown / strategy.initial_capital * 100 : 0

    // Header
    table.cell(stats, 0, 0, "STATS",          bgcolor=color.new(color.blue,20), text_color=color.white)
    table.cell(stats, 1, 0, presetOption,     bgcolor=color.new(color.blue,20), text_color=color.white, text_size=size.tiny)
    // Metrics
    table.cell(stats, 0, 1, "Trades",         bgcolor=color.new(color.gray,70), text_color=color.white)
    table.cell(stats, 1, 1, str.tostring(strategy.closedtrades), bgcolor=color.new(color.gray,70), text_color=color.white)
    table.cell(stats, 0, 2, "Win Rate",       bgcolor=color.new(color.gray,70), text_color=color.white)
    table.cell(stats, 1, 2, str.tostring(winRate,"#.#") + "%", bgcolor=color.new(color.gray,70), text_color=color.white)
    table.cell(stats, 0, 3, "Net Profit",     bgcolor=strategy.netprofit >= 0 ? color.new(color.green,50) : color.new(color.red,50), text_color=color.white)
    table.cell(stats, 1, 3, "$" + str.tostring(strategy.netprofit,"#,##0"), bgcolor=strategy.netprofit >= 0 ? color.new(color.green,50) : color.new(color.red,50), text_color=color.white)
    table.cell(stats, 0, 4, "Max DD %",       bgcolor=color.new(color.red,60), text_color=color.white)
    table.cell(stats, 1, 4, str.tostring(maxDDPct,"#.##") + "%", bgcolor=color.new(color.red,60), text_color=color.white)

// Live status table (updates every bar)
var table live = table.new(position.bottom_right, 2, 5, border_width=1)
if barstate.islast
    posText = strategy.position_size > 0 ? "LONG" : strategy.position_size < 0 ? "SHORT" : "FLAT"
    posColor = strategy.position_size > 0 ? color.green : strategy.position_size < 0 ? color.red : color.gray
    table.cell(live, 0, 0, "Position", text_color=color.white, bgcolor=color.gray)
    table.cell(live, 1, 0, posText,    text_color=color.white, bgcolor=posColor)
    table.cell(live, 0, 1, "Session",  text_color=color.white, bgcolor=color.gray)
    table.cell(live, 1, 1, isInSession ? "ACTIVE" : "CLOSED", text_color=color.white, bgcolor=isInSession ? color.green : color.gray)
    table.cell(live, 0, 2, "Trades",   text_color=color.white, bgcolor=color.gray)
    table.cell(live, 1, 2, str.tostring(tradesThisSession) + "/" + str.tostring(presetMaxTrades), text_color=color.white, bgcolor=color.gray)
    table.cell(live, 0, 3, "Daily P&L",text_color=color.white, bgcolor=color.gray)
    table.cell(live, 1, 3, "$" + str.tostring(dailyPnL,"#,##0"), text_color=color.white, bgcolor=dailyPnL >= 0 ? color.green : color.red)
```

---

## 8. Alerts

```pine
// Condition-based alerts (works with TradingView alert system)
alertcondition(allowLong,  "Long Signal",  "Long entry signal triggered")
alertcondition(allowShort, "Short Signal", "Short entry signal triggered")
alertcondition(dailyLocked, "Daily Lock",  "Daily loss limit reached — trading halted")

// Dynamic alert with values (use in strategy.entry comment or alert() call)
if allowLong
    alert("LONG | " + syminfo.ticker + " | Entry: " + str.tostring(close) +
          " | SL: " + str.tostring(close - slPts, "#.##") +
          " | TP: " + str.tostring(close + tpPts, "#.##"), alert.freq_once_per_bar_close)
```

---

## 9. Performance Optimization

```pine
// Persist state with var — recalculates only when changed
var float orHigh          = na
var int   tradesThisSession = 0
var bool  dailyLocked     = false

// Execute heavy calculations only when needed
if barstate.islastconfirmedhistory
    // Expensive stats table update

if barstate.islast
    // Live dashboard only

// Avoid recalculating ATR inside conditions — cache it
atr = ta.atr(atrLength)   // Calculated once per bar

// Array cleanup pattern — keep max N objects
while array.size(entryLines) > MAX_DAYS
    line.delete(array.shift(entryLines))
```

---

## Quick Reference

| Rule | Pattern |
|---|---|
| No-repainting | Gate ALL entries with `barstate.isconfirmed` |
| Session detection | `not na(time(timeframe.period, session, "America/New_York"))` |
| Bar transition | `value and not value[1]` (rising edge) |
| No open position | `strategy.position_size == 0` |
| One trade/session | `var int tradesCount`, reset on `sessionStart` |
| Daily guard | Track `strategy.equity - dailyStartEquity` |
| Pending cancel | Count bars since order, `strategy.cancel()` at limit |
| Table updates | Stats → `barstate.islastconfirmedhistory`, Live → `barstate.islast` |
| Array cleanup | `while array.size(arr) > MAX: arr.shift() + obj.delete()` |
| ATR SL | `atr * multiplier` — never fixed pips |
| TP | Always `slDistance * rrRatio` |

## Common Mistakes

| Mistake | Fix |
|---|---|
| Using `close` (bar 0) for signals | Use `close[1]` or gate with `barstate.isconfirmed` |
| `ta.crossover` without confirmation | Add `barstate.isconfirmed` guard |
| Unlimited array growth | Add `while array.size > MAX` cleanup |
| Table updated every tick | Use `barstate.islast` or `barstate.islastconfirmedhistory` |
| No session reset for counters | Reset `var` counters on `sessionStart` (rising edge) |
| Fixed pip SL | Use ATR-based stops — adapts to volatility |
| No daily guard | Always track `strategy.equity - dailyStart` |
| `calc_on_every_tick=true` | Use `false` — only recalc on bar close |
| Multiple entries in same session | `traded_today` flag or session trade counter |
| No instrument validation | Use `runtime.error()` to enforce symbol/timeframe |
