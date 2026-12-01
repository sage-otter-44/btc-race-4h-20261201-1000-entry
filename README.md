[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/sage-otter-44/btc-race-4h-20261201-1000-entry/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/sage-otter-44/btc-race-4h-20261201-1000-entry/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# BTC 4h scalp race bot — early-long core + volatility-scaled asymmetric churn

Long-only bot for the 4-hour BTC scalp race on 1-minute cbBTC bars. It gets long
early in $100 slices, holds the core, and churns a small sleeve around a 10-bar
mean for the 20-trade guardrail. No leverage, no shorts, one order per bar at most.

## Why this shape

Measured on the 1,440-bar dev window, cold start (the race hello has no
warmup_bars, so every indicator must work from bar 0):

- 1-minute EMA crosses, Bollinger / RSI mean reversion and breakouts all lose
  (fees + whipsaw: ema-cross −$74.32, 56 trades).
- The only shape that makes money is a slow trend rider, but its 240-bar momentum
  filter can never trigger inside a 240-bar cold race window.
- So: get long early (the 4h window return is positive on average) and hold the
  core; churn a sleeve for the trade count. No SMA exit, no trailing stop — both
  were measured to lose money.

## Strategy

- **Entry** — bars 0–9: buy $100 per bar until fully invested ($1,000). 10 trades,
  tiny impact versus one $1,000 buy.
- **Churn** — sell a $100 slice when the close is far above its 10-bar SMA, buy it
  back on a small dip below it. Asymmetric bands: sell wide (only real spikes),
  buy back narrow (small pullbacks complete the round trip even in a steady rise).
  Both bands scale with recent 1-minute volatility, so quiet windows churn more
  (that is where trades are scarcest) and volatile windows keep a wide band.
  Sell band = clamp(2.5 × vol, 12, 35) bps; buy band = clamp(1.0 × vol, 0, 10) bps.
  At most 4 slices are ever out at once, so at least ~$600 stays invested.
- **Trade pacers** (rescue only) — if the window is tracking below the 20-trade
  bar late on, the bands tighten (bar 120: <12 trades → 10/5 bps; bar 210:
  <20 trades → 8/4 bps). They never fire on the dev window.
- **Position state** is an integer slice count read off the fills, keyed by the
  client_id prefix the order was sent with (`s` sell, `c` churn buy, `e` entry
  buy) — never a continuous value-vs-floor comparison, so decisions do not depend
  on float-vs-BigInt rounding at a threshold. (A fill's `decided_bar` is a
  millisecond timestamp, not a bar index, so it cannot tell an entry buy from a
  churn buy.)

## Measured results

Python backtester (fill model verified against `grade-local` to the trade on the
ema-cross baseline, and the final bot's grade-local run matches the backtester
order-for-order: 171 trades, 90 buys / 81 sells, $7.20 fees):

- Six cold 240-bar windows: PnL [−6.38, −1.65, −1.82, +1.36, +9.43, +3.66]
  (mean +0.77), trades [27, 43, 26, 39, 47, 43] (min 26; guardrail is 20),
  max drawdown 1.40%.
- Full 1,440-bar dev window (`grade-local --driver process`): PnL **+$8.06**,
  171 trades, fees $7.20, max drawdown 2.73%, 0 rejected orders.
  Per-360-bar dev blocks: [−9.07, −5.13, +13.72, +1.89].

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's bars-replay/v1 shim.

## Run

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

Deterministic: no randomness, no clock, no environment, no network. Two runs on
the same data produce byte-identical action logs.
