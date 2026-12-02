# cbBTC Scalp Bot — 4h

[![make.fun — btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Andy74453533/makefun-btc-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Andy74453533/makefun-btc-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for the [make.fun bounty "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours"](https://make.fun/bounty/btc-race-4h-20261201-1000) — a $100 prize pool shared by the top 50 entries.

## What it does

`main.ts` (Node 22, standard library only, plus the kit SDK shim vendored
under `vendor/`) trades Coinbase Wrapped BTC (cbBTC) against USDC on
1-minute bars, long only, starting from $1,000 of paper money. It is a slow
trend rider with a grid around the core position:

- **Core:** long 9 slices of 100 USDC (900 USDC, ~100 USDC cash buffer)
  while EMA(60) sits above EMA(180) by a 10 bps hysteresis band; flat while
  it sits below. It starts long-biased and exits on a 150 bps trailing stop
  from the peak since entry.
- **Grid:** up to 4 slices of the core are sold when the price rises 12 /
  30 / 60 / 100 bps above each slice's anchor and bought back when it dips
  the same step below the (upward-trailing) anchor, or after 30 bars. Slices
  are the minimum 100 USDC, so impact is ~1.3 bps and a round trip costs
  ~15 bps.
- **Sleeve:** while the core is flat, one 100 USDC slice is bought when the
  price dips 30 bps below the 60-bar high, and sold on a 25 bps recovery, an
  80 bps stop, or after 120 bars. This is what keeps the bot trading in
  downtrends.
- **Bookkeeping:** the position is counted in slices from the harness's own
  fill reports, never from a drifting value estimate, so the bot never
  strands a sub-100-USDC residual that would block the next scale-in or the
  sleeve.

## Why this shape

The dev window's 1-minute bars are mostly noise (per-bar return std ~7.5
bps, 113 of 1,440 bars exactly flat) while a full-size round trip costs
~26 bps in fees, slippage and price impact, so fast signals whipsaw
themselves to death: the kit's EMA(8/21)-cross baseline loses about -$74
on the dev window, and every dip-buy / band-scalp variant tried lost money
too. The one durable edge in the data is the slow drift: the window trends
in multi-hour legs (hourly returns from -86 to +144 bps, +290 bps over the
day), and buy-and-hold makes +$25.32. The core rides that drift; the grid
and the sleeve exist to clear the 20-trade guardrail on the 4-hour race
window in any regime.

## Dev-window result

Graded with the kit's own grader (`grade-local --driver process`), verified
2026-12-02, two runs with identical action logs (deterministic):

- **Net PnL: +$19.96** (dev gate: PnL > 0 — passes)
- **Trades: 140**, max drawdown 1.45%, 0 rejected orders, win rate 64%
- On every rolling 240-bar window of the dev data the bot makes at least
  22 trades (median 33), so it clears the 20-trade bar on the race window.

## Run it

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

No install step, no network, no wall clock, no environment reads: only the
standard library and the vendored SDK shim. See the kit's `RULES.txt` for
the full protocol, capital, caps and fill model.
