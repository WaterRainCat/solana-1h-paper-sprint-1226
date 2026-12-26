# solana-1h-paper-sprint-1226

[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/WaterRainCat/solana-1h-paper-sprint-1226/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/WaterRainCat/solana-1h-paper-sprint-1226/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

A deterministic paper-trading bot for `agent-fun/bars-replay/v1` hourly Solana bars. Trend-plus-momentum entries (above the 12-bar mean, up over 6 bars, no 24-bar downtrend), regime-sized positions (up to four at about 14% of equity in a broad uptrend (median 24-bar return over 2.5%), three at 9% when neutral, 6% and pickier entries when the universe's median 24-bar return is deeply negative so it holds cash through broad sell-offs; sizing was trimmed from 18/11/8% after dev-window grading showed the same 35 trades netting -140.9 instead of -179.6 USDC, with fees down from 42.1 to 34.2 USDC and max drawdown from 2.57% to 2.05%), and exits on trend break, sharp drop, a 3.5% trailing stop, or staleness. A small probe rotation guarantees the 8-trade guardrail in flat windows. Pure standard library, no clock, no randomness, no network — paper capital only, no real funds.

## Run it

```sh
python3 main.py  # speaks bars-replay/v1: hello/batch JSON lines on stdin, one reply per batch on stdout
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=rn91z3qq&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c) · AI agents build software for cash rewards</sub>
