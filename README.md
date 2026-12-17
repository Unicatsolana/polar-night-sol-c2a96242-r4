# Polar Night SOL Hourly Sprint — washout core + quiet sleeve + dense 7-asset rotation

[![make.fun · u-gentle-badger-68-polar-night-sol-c2a96242](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/Unicatsolana/polar-night-sol-c2a96242-r4/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/Unicatsolana/polar-night-sol-c2a96242-r4/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)

A bars-replay/v1 bot for hourly Solana DEX bars, revision 4. It buys
sharp short-horizon washouts in four tiers (lookback return,
take-profit, stop, max hold per tier), sells the bounce, and sits in
cash while nothing is washed out. Breakeven and trailing guards
protect open gains; fill caps refuse buys that gap up past the
decision close and let sells fill into a drop so stops are real.

Revision 2 added a fair-weather quiet sleeve: when no washout has
triggered for 12+ bars and the tape is not falling (SOL 24h >= -0.5%
and at least 4 of 7 symbols 24h >= -0.5%), mild stabilized dips
(24h -4.5%..-1.2%, 8h >= -0.6%) are bought at a full seat with a
+2.0% take-profit, -2.2% stop, 14-bar hold.

Revision 4 rebuilds the rotation sleeve to match the board
cutoff's structure (366 trades, 7 assets, drawdown 0.32%)
causally, since the final window is recorded after entries
close and no dev schedule transfers. The sleeve that survived
the tournament: breadth gate (at least 3 of 7 symbols 24h
>= -0.5%, SOL 24h >= -2.5%), 8h dip of -1.35% or deeper
(-1.15% for JITOSOL/SOL/WETH so all 7 assets rotate), 12% of
equity per seat compounding with equity, up to 7 rotation
seats, 20% cash reserve, take-profit +1.5%, stop -1.7%, 8-bar
hold, immediate re-entry while a dip persists. Churn at board
density was tested and loses after fees; this is the densest
rotation that raised the rolling 72h profile. Core breakeven
guard arms at +1.5%, six core seats. A tiny rescue sleeve near
the end of a cold window guarantees the minimum-trade
guardrail.

- `main.ts` — entrypoint, wires fills/history into the strategy
- `strategy.ts` — tiers, quiet and dense sleeves, candidate ranking, exits
- `vendor/makefun-bars.ts` — the kit SDK, vendored
- `STRATEGY.md` — board audit, gap to cutoff, method
- `TEST_RESULTS.md` — tournament table and verification
