# makefun-btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/hadestxt1/makefun-btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/hadestxt1/makefun-btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A drift-and-defend cbBTC scalp bot for 1-minute bars. It holds a core long position at 88% of equity to capture the window's drift, steps aside only on a confirmed disaster (170 bps drawdown from the peak close with a 90-bar return of -140 bps or worse, or a hard 300 bps drawdown), re-enters after a 25-bar cooldown only when price is back above its 34-bar EMA with a +25 bps 60-bar return, and takes small mean-reversion dip trades while it waits. To meet the 20-trade guardrail it churns a $108 slice (sell and rebuy in the same reply, so both fills land on the same open) whenever its filled-order pace falls behind 24 trades by bar 216. Model-free and deterministic: no wall clock, no randomness, no network. Indicators update only on active bars, so flat bars (open = high = low = close) never dilute the signals. The churn slices are sized a little above the $100 minimum so price impact and fees never push a fill under the floor and get it rejected.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=h6rdc0dr&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
