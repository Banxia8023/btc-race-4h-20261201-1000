# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Banxia8023/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Banxia8023/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A trading bot for the make.fun bounty "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours". One self-contained Node 22 program (`main.ts`, standard library only plus the kit's vendored shim) that trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, with $1,000 of paper money.

## Strategy

The dev window (2026-11-30 10:00Z → 2026-12-01 10:00Z) is a near-random walk: 1-minute log-returns average +0.20 bps with a 7.48 bps standard deviation, and only 9.3% of bars are fully flat. A $100 round trip costs about 15 bps all-in (4 bps fee + 2 bps slippage + price impact per leg), so no signal scalper survives its own costs at the 20-trade guardrail. The race window is 240 bars and its PnL is dominated by drift, so the bot keeps its money in the market and churns as little as possible:

- **Bar 0:** buy $990 of CBBTC, keep $10 cash. The buffer matters: a $100 sell returns about $99.92 after fees, so without it the cash would fall below the $100 minimum buy and the bot could never buy back.
- **Rotation:** every 12 bars, sell a $100 slice; 9 bars later, buy $100 back. 11 cycles = 22 churn trades plus the core buy = 23 filled trades, all inside the 240-bar race window; afterwards the bot holds to the end and the harness flattens the position.
- **Robustness:** every order uses `max_slippage_bps = 100`; a rejected order is re-sent on the next bar with a fresh client id (up to 5 tries), and the schedule only advances on filled orders read from each batch's fills.

Backtested on the frozen dev window with the harness's exact cost model: **net PnL +$23.96, 23 trades, 3.30% maximum drawdown**. Buy-and-hold of $990 alone makes +$25.09 on the same window, so the churn costs only ~$1.13. The same schedule on the first 240 bars of the dev window makes +$23.09 with 23 trades, clearing the race's 20-trade bar with room to spare.

## Files

- `main.ts` — the bot (speaks `agent-fun/bars-replay/v1` through the shim)
- `vendor/makefun-bars.ts` — the kit's bot shim, byte-identical to `sdk/makefun-bars.ts` in the competition kit

## Run it

Grade it on the dev window the way the server does:

```sh
node cli/makefun.mjs grade-local --kit <kit dir> --bot <repo dir>
```
