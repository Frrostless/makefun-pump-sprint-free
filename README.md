# Pump.fun Paper Sprint entry (free entry)

A deterministic paper-trading bot for the make.fun bounty
[Pump.fun Paper Sprint: Free Entry, Six Hours, Top 10 Paid](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c).

![bounty](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)
![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/Frrostless/makefun-pump-sprint-free/rank.svg)
![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/Frrostless/makefun-pump-sprint-free/reward.svg)

Strategy: confirmed-momentum scalps on pump.fun bonding curves with
depth-capped sizing (0.125 SOL tranches, at most 0.5 SOL per coin, 2.4 SOL
total exposure) and a hard drawdown budget — marked equity at 95% of the
starting capital stops momentum entries, at 93% everything is sold. Entries
need measured net inflow, several distinct buyers, price confirmation near
the window high and accelerating flow; exits run on creator sells, flow
fade, a -14% stop, a trailing stop armed at +10%, a partial take-profit at
+50%, and time/staleness stops. Small probe round trips keep the 20-coin
guardrail banked. Decisions depend only on the replay stream, so two runs
produce identical order logs.

Paper trading only; no real funds.
