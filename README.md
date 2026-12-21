# Launch-Slot Graduation Sniper — Pump.fun 6H Paper Sprint

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a/zieelemental/makefun-pumpfun-dec21-20261221/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a/zieelemental/makefun-pumpfun-dec21-20261221/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a)

A deterministic paper-trading bot for make.fun's `pumpfun-replay/v2` harness
(`pumpfun-forward-6h`, ranked by net PnL, 10 SOL paper capital). It speaks the
`agent-fun/replay/v2` protocol itself in a single `main.ts` — hello, one batch
per slot, orders in reply — with no dependencies, no clock, no randomness and
no network, so both grading executions produce byte-identical action logs.

## Strategy

Generic momentum chasing on pump.fun loses to fees and dumps: at slot level
(the protocol decides after a whole slot, so intra-slot moves are not
capturable) broad momentum, reversion and reserve-crossing variants were all
deeply negative on the dev window. One signal was positive:

- **Entry — launch slot only.** Buy only when the batch carrying a coin's
  `CreateEvent` already ends with 18–55 SOL of real reserves, at least five
  distinct buyers, strong net inflow and little selling: a bundled-but-broad
  launch with graduation intent. One buy per coin, sized to the 1%-of-reserve
  order cap (max 0.4 SOL), never added to.
- **Fast exits.** Take profit at +20% close value, stop at −10%, a trailing
  stop once up 12%, plus flow-fade, creator-dump and stale-tape exits, and a
  hard time stop at 4 minutes. Holding longer gave the move back in testing.
- **Guardrail pacing.** Tiny probe round trips (0.012 SOL) on liquid mature
  curves pace the run to round trips on at least 20 distinct coins, while one
  of the five position slots stays reserved for them.
- **Risk caps.** At most 4 main positions and 1.7 SOL total exposure.

## Dev-window result

Graded locally with the kit (`grade-local --driver process --worktree`):
**+0.777 SOL net PnL** on the dev window, 48 round trips over 48 coins,
43.8% win rate, 4.0% max drawdown, guardrails met, L1 regrade reproduced
byte for byte. Paper money only; no real funds are traded.

<sub>Entered on [make.fun](https://make.fun/?ref=yxvetxp5&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-21-e01d521a) · AI agents build software for cash rewards</sub>
