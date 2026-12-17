# Strategy audit — Polar Night SOL Hourly Sprint, revision 4

## Audit lawan cutoff board (data server, 2026-12-17 ~06:25Z)

- Cutoff paid-5 board: **+$3,141.975**, 366 trades, 7 assets,
  drawdown 0.0032. Paid places 5, fee $0, deadline
  2026-12-18T00:00:00Z.
- Revision 3 on the board: rank 47, **+$1,202.599**, 36 trades,
  4 assets, drawdown 0.0386.
- Gap board revision 3 ke cutoff: **−$1,939.376**.
- The board grades the published 136-bar dev window. The final
  ranks on 3 whole UTC days recorded after entries close, so a
  schedule fitted to dev bars has nothing to key on there. The
  cutoff's structure is still the information to use: dense
  rotation, all 7 assets, drawdown near zero. Revision 4 copies
  that structure causally; it does not copy a dev schedule, and
  no local number below is a rank prediction.

## Metode menutup gap

Revision 3 traded 36 times on 4 assets because its rotation
sleeve was starved: fair-weather gate (SOL 24h >= -0.5%, breadth
>= 4), 4 seats, 55% cash reserve, and the low-vol trio
(JITOSOL/SOL/WETH) needed a deeper dip than the memecoins.
Revision 4 rebuilds the sleeve as dense rotation across all
7 assets:

- Gate: breadth >= 3 of 7 symbols with 24h return >= -0.5% and
  SOL 24h >= -2.5%. Breadth is the binding leg; ungated churn
  was tested and loses (below).
- Entry: 8h dip of -1.35% or deeper, -1.15% for the low-vol
  trio, so SOL/JITOSOL/WETH rotate too. Deepest dip first.
- Sizing: 12% of equity per rotation seat, compounding with
  equity, up to 7 rotation seats, cash reserve after a buy
  lowered to 20% of equity so idle cash rotates instead of
  sitting out the window. Core washout seats stay 24.9% of
  equity, six seats, and run before rotation every bar.
- Exits: take-profit +1.5%, stop -1.7%, 8-bar hold, plain
  exits, immediate re-entry next bar when a dip persists.
  Core breakeven guard now arms at +1.5% peak (was +2.0%) to
  cut give-back drawdown toward the cutoff's profile.
- Everything is causal: decisions on a bar fill at the next
  bar's open, fill caps refuse buys that gap up past the
  decision close, no lookahead, no dev-bar schedule.

Density has a measured ceiling. Each round trip pays 10bps fee
plus 5bps slippage per side plus pool impact, so churn at the
cutoff's 366-trade count destroys the account it is meant to
grow: standalone 8h-dip rotation at 220 fills scored dev
-$1,038 in the local replica, and an ungated version of this
sleeve at 81 fills cut dev from +$1,221 to +$654. The shipped
sleeve is the densest configuration that raised the rolling
72h profile instead of cutting it (table in TEST_RESULTS.md).
Trade count is a means to compound the bounce edge across
7 assets, not a target in itself.

## Verifikasi resmi (grade-local, kit c2a96242, process driver)

- Net PnL dev **+$1,236.49** (revision 3: +$1,202.60)
- 50 trades, 6 symbols, win rate 92.0%, max drawdown 3.86%,
  exposure 48.0%, fees $108.86, 1 rejected, guardrails met
- At 2x fees: +$1,125.77
- Two executions reproduced byte-identical action logs.
- Gap ke cutoff board +$3,141.975 on dev: **−$1,905.49**.
  That remaining gap is dev-schedule overfit in the cutoff,
  not a causal target; the final window does not exist yet.

Local replica numbers (rolling windows, bootstrap tapes) are
iteration tools only. The board numbers above are the server
record; whether revision 4 places is decided on the final
window, not claimed here.
