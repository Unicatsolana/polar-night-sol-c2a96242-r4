# Test results — u-gentle-badger-68-polar-night-sol-c2a96242 (Polar Night SOL Hourly Sprint), revision 4

Paid places: 5. Fee $0. Deadline 2026-12-18T00:00Z. Harness
bars-replay/v1, capital $10,000, max weight 2500 bps, max 10 open
positions, 16 orders/bar, fee 10 bps, slippage 5 bps, guardrails
>=8 trades and <=25% max drawdown, prize only above buy-and-hold.
Submission rule Force_Last: this entry replaces revision 3 as the
final entry. Final is a fresh 72h window recorded after entries
close (cold start), so dev-window schedules cannot transfer.
Board audit and method: STRATEGY.md.

## Metode

Local replica of the harness economics (fill at next bar open,
5 bps slippage, constant-product impact, 10 bps fee,
max-slippage cap from decision close, flatten at last close).
It reproduces revision 3 closely (dev +$1,221 sim vs +$1,202.60
official, 36 fills, DD 3.86%) and revision 4 (dev +$1,260 sim
vs +$1,236.49 official). Rolling = 65 cold-start 72h windows
inside the dev tape. Bootstrap = 120 joint block-resampled 72h
tapes per drift scenario, scored against the equal-weight
buy-and-hold baseline the prize gate uses. Local numbers are
iteration tools only; board numbers are the server record.

Variants tested: ungated and gated rotation at triggers
0.3-3.0%, lookbacks 2-24h, seats 3-15%, reserves 5-65%, gates
from fair-weather to none; core trigger scaling x0.5-0.9;
entry/exit tranche ladders; volatility z-score triggers;
relative-strength triggers; basket participation sleeves.
Churn, ladders, z-scores and baskets all cut the rolling
profile. One configuration raised it: breadth >= 3 gate,
8h dip -1.35% (-1.15% low-vol trio), 12% compounding seat,
7 rotation seats, 20% cash reserve, TP +1.5%, stop -1.7%,
8-bar hold, plus core breakeven arm +1.5% and six core seats.
Neighbours (trigger 1.25-1.45%, seat 11-14%, reserve 20-30%)
land within ~$30 on dev and keep rolling median $155-169, so
the chosen point is a plateau, not a cliff edge.

## Turnamen (sim lokal)

| Varian | Dev $ | Roll med $ | Roll mean $ | Worst $ | Pos | Fills dev | Assets |
|---|---:|---:|---:|---:|---:|---:|---:|
| Revision 3 (board rank 47) | 1,221 | 158 | 222 | -63 | 57/65 | 36 | 4 |
| Standalone dense rotation, ungated | -1,038 | -464 | -404 | -647 | 0/65 | 220 | 7 |
| Core + ungated sleeve | 654 | 104 | 104 | -333 | 40/65 | 81 | 7 |
| Core + basket participation | 1,099 | 87 | 160 | -219 | 39/65 | 74 | 7 |
| **Revision 4: gated dense rotation** | **1,260** | **166** | **246** | **-33** | **61/65** | **54** | **6** |

Bootstrap 72h tapes, median margin over buy-and-hold:
revision 3 +$346 / +$143 / -$63 at drift -0.05% / 0 / +0.05%
per hour; revision 4 +$325 / +$91 / -$51, beating buy-and-hold
in 99/120, 75/120 and 52/120 tapes. Rotation participation
helps the rising-tape prize gate without giving back the
falling-tape washout edge.

## Verifikasi resmi

Grade-local (kit c2a96242, `--driver process`, worktree), two
executions byte-identical:

- Net PnL dev **+$1,236.49** (revision 3: +$1,202.60; +$33.89)
- 50 trades, 6 symbols, win rate 92.0%, max drawdown 3.86%,
  exposure 48.0%, fees $108.86, 1 rejected, guardrails met
- At 2x fees: +$1,125.77
- Gap ke cutoff board paid-5 +$3,141.975: **-$1,905.49** on
  dev. No causal variant tested came within $1,700 of that
  cutoff; the ones that traded at board density lost the most.
