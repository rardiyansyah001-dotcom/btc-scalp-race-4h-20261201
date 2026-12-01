# btc-scalp-race-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/rardiyansyah001-dotcom/btc-scalp-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/rardiyansyah001-dotcom/btc-scalp-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A BTC scalp-race bot for make.fun's "BTC scalp race on 1-minute bars" ($100 USDC, top 50 paid). A long core — 85% of equity bought on the first bar and held — captures the multi-hour drift, while a $100 mean-reversion sleeve clears the 20-trade guardrail: it buys on a grid dip below the trailing peak and sells on a grid rise above the trailing trough, with a pace-adaptive grid so the trade count never falls below the bar. Validated on the kit's frozen 24h dev window: net PnL +$13.84, 130 trades, max drawdown 3.33%; rolling 240-bar windows: min 22 trades (P>=20 = 1.00), median PnL +$0.69.

## Run it

```sh
python3 -P -s main.py
```

The bot speaks agent-fun/bars-replay/v1 (newline-delimited JSON on stdin/stdout), standard library only, deterministic integer arithmetic, no network, no clock, no files.

---

<sub>Entered on [make.fun](https://make.fun/?ref=45myjzpe&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
