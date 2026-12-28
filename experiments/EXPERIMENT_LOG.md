# commit_crew experiment log

All versions: official `--check --all` passed; 0 crashes, NFZ violations, invalid actions and fallbacks on public maps.

| Version | Change | pub_01 | pub_02 | pub_03 | pub_04 | Composite | Fresh variants vs v0 (n=32) |
|---|---|---:|---:|---:|---:|---:|---:|
| v0 | baseline | 625.30 | 579.70 | 627.64 | 553.18 | 583.47 | - |
| v1 | freshness counted from LOAD tick | 644.82 | 582.35 | 609.24 | 577.94 | **595.89** | +2.99 ± 3.08 |
| v2 | v1 + surge ramp forecast, direct flight home when cheaper | 646.95 | 577.76 | 609.24 | 543.36 | 579.04 | +2.70 ± 3.08 |
| **v3** | v2 + fleet 1 HEAVY, 4 SCOUT, rest RUNNER | 651.87 | 562.59 | 628.56 | 596.52 | **595.70** | +0.83 ± 4.66 |

Variants are jittered public maps (`bench.py`); ± is one standard error of the paired difference.
No version is statistically better than v0 on fresh variants. Single-map scores move about ±30 from tiny timing changes.

v3 minus v2 fleet effect: +5.35 ± 3.75 (24 variants, seeds 100-105), about -1.9 (32 variants, seeds 500-507). Inconclusive.
v3 per map on fresh variants: pub_01 +4.6, pub_02 -18.3, pub_03 +15.5, pub_04 +1.5.

## Fleet sweep (v1 planner, public + 2 variants per map; H/S = heavies/scouts, rest runners)

| Fleet | Public | Variant avg | Delivered | On time | >7.5 kg delivered (of 32.8) | Efficiency | Flying % |
|---|---:|---:|---:|---:|---:|---:|---:|
| H0 S0 | 571.42 | 553.96 | 84.9 | 73.1 | 0 | 92.0 | 70.5 |
| H0 S4 | 582.39 | 588.95 | 91.8 | 79.5 | 0 | 91.4 | 68.5 |
| H0 S7 (1 crash, fixed in v2) | 564.25 | 602.51 | 91.6 | 80.9 | 0 | 89.7 | 63.1 |
| H0 S12 | 537.03 | 539.55 | 74.0 | 71.9 | 0 | 92.7 | 39.3 |
| H1 S2 | 601.36 | 593.54 | 90.6 | 79.2 | 4.2 | 92.7 | 71.0 |
| **H1 S4** | 597.72 | 599.45 | 91.9 | 79.6 | 4.8 | 92.1 | 68.1 |
| H2 S2 | 576.07 | 584.41 | 89.1 | 75.9 | 8.1 | 92.7 | 71.6 |
| H2 S5 | 573.21 | 595.76 | 89.9 | 77.5 | 8.0 | 90.9 | 67.5 |
| H3 S3 | 582.15 | 577.80 | 86.8 | 74.5 | 9.2 | 91.5 | 70.6 |
| H4 S3 | 568.82 | 562.18 | 83.3 | 69.5 | 11.2 | 91.5 | 72.3 |
| H6 S0 | 478.47 | 491.29 | 69.1 | 56.2 | 12.3 | 89.8 | 74.6 |

Weights x1.6 (variant avg): H0S3 492, H1S4 509, H2S3 520, H3S2 519. Budget 750: H0S3 545, H1S4 538, H1S2 546.

## Tried and rejected
MAX_STOPS 3/6, LAUNCH_RESERVE 5/10, more seeds/exact checks, AVOID_PAD 3, per-trip overhead
(+5.7 on tuning seeds, -0.4 ± 3.7 on fresh), energy cost in ranking, useful-work bonus, scarcity boost, one-trip look-ahead (worse).

## Ceilings (benefit given for free in scenario copies; public / variant avg; reference 595.70 / 598.14)
Unlimited pads 595.99 / 598.64. Free recon 612.15 / 599.26. Free relay to hub nearest destination 638.13 / 626.72.

## Reproduce
    python3 experiments/bench.py experiments/commit_crew_v0_baseline.py commit_crew.py --variants 8 --seed0 500
    python3 experiments/check_freshness.py experiments/commit_crew_v0_baseline.py commit_crew.py
    python3 experiments/fleet_sweep.py commit_crew.py 2 0 0,4 1,4 2,2
    python3 experiments/upper_bounds.py commit_crew.py 3 0 base pads recon relay
    python3 experiments/diagnose.py commit_crew.py

# Stage 3: fleet-wide multi-trip planning (v4)

| Version | Change | pub_01 | pub_02 | pub_03 | pub_04 | Composite |
|---|---|---:|---:|---:|---:|---:|
| v3 | previous champion | 651.87 | 562.59 | 628.56 | 596.52 | 595.70 |
| **v4** | fleet plan, up to 3 trips per drone | 637.03 | 601.62 | 626.44 | 585.14 | **604.33** |

Paired v4 - v3, points per map (± one standard error). 0 crashes, NFZ, invalid, fallbacks everywhere.

| Set | Seeds | n | Difference |
|---|---|---:|---:|
| Tuning | 700-703 | 16 | +11.5 ± 5.2 |
| Fresh | 800-805 | 24 | +13.3 ± 4.1 |
| Fresh | 900-907 | 32 | +5.1 ± 4.1 |
| **Fresh pooled** | | 56 | **+8.6 ± 2.9** |
| Private-like | p800-806 | 28 | +3.2 ± 4.4 |
| Private-like | p900-907 | 32 | +2.0 ± 3.6 |
| **Private-like pooled** | | 60 | **+2.6 ± 2.8 (not significant)** |

Worst single variant (seeds 900+): fresh 517.5 vs v3 543.6; private-like 361.9 vs v3 406.1.
Flying empty (seeds 900-903): 56% -> 54%; detours to a farther hub 23% -> 19%; orders per trip 1.08 -> 1.08.

Rejected: TAU 20/80, LNS_ROUNDS 0/30, end-position value (tie), fleets H0S4/H2S3 (normal), H1S2/H2S3/H2S1/H3S2 (private-like).
Recon rejected: 17/24 zones already scanned in passing; free-scan ceiling +1.0 ± 3.5.
"Private-like" maps are our guess from the guide's description, not official data.

    python3 experiments/compare.py 8 900 "v3||" "v4||"      # fresh
    python3 experiments/compare.py 8 p900 "v3||" "v4||"     # private-like
    python3 experiments/empty_flying.py commit_crew.py 4 900

# Stage 4: charging-pad planning (v5)

Engine: each hub charges at most `charge_pads` drones per tick, lowest battery % first, even drones with no job.
v5: (1) only the drones closest to launching a job request a pad; (2) the fleet plan waits behind other drones' planned charging.

| Version | pub_01 | pub_02 | pub_03 | pub_04 | Composite |
|---|---:|---:|---:|---:|---:|
| v4 | 637.03 | 601.62 | 626.44 | 585.14 | 604.33 |
| **v5** | 637.03 | 601.62 | 656.68 | 571.26 | 603.03 |

| Paired v5 - v4 | Seeds | n | Difference | Worst map v4 -> v5 |
|---|---|---:|---:|---:|
| Private-like (tuning) | p1000-1003 | 16 | +11.7 ± 2.6 | 426.1 -> 438.2 |
| Private-like (fresh) | p1100-1106 | 28 | +6.7 ± 3.1 | 412.2 -> 396.9 |
| Normal (fresh) | 1100-1106 | 28 | +7.3 ± 2.6 | 529.9 -> 521.7 |

Ablation (tuning seeds): pad order only +8.0 ± 2.8, queue forecast only +1.6 ± 2.5, both +11.7 ± 2.6.

# Stage 5: private-map robustness audit (v6)

`private_suite.py` builds maps from scratch (7 single-stress kinds, 7 combinations). They are our interpretation of the guide, not the hidden maps.
v6 = v5 + two changes: (1) "hold": hover when every hub is blocked but one opens in time; (2) no HEAVY at budgets <= 750 (2 SCOUT + RUNNERs).
Public scores are unchanged from v5 (603.03).

| Paired test | n | Mean | Worst map | Worst 20% | Crashes |
|---|---:|---:|---:|---:|---|
| v5 vs v4, suite seeds 0-2 | 42 | +13.6 ± 3.0 | 258 -> 272 | 400.8 -> 414.4 | 0 -> 0 |
| hold vs v5, severe storms 39-44 | 30 | +2.6 ± 2.6 | 439 -> 439 | 462.3 -> 467.4 | 1 -> 0 (NFZ 6 -> 1) |
| hold vs v5, severe storms 500-505 (fresh) | 30 | +1.6 ± 1.9 | 416 -> 470 | 473.4 -> 482.5 | 1 -> 0 |
| hold vs v5, suite 304-305 | 28 | 0.0 (identical) | - | - | 0 -> 0 |
| H0S2 vs H1S4 at budget <= 750, 400-404 (discovery) | 15 | +6.0 ± 4.4 | 313 -> 299 | 316.6 -> 320.0 | 0 |
| H0S2 vs H1S4 at budget <= 750, 410-419 (fresh) | 30 | +11.3 ± 4.3 | 237 -> 241 | 282.0 -> 285.3 | 0 |
| v6 vs v5, suite 600-601 (fresh) | 28 | +2.6 ± 2.6 | 286 -> 283 | 409.2 -> 424.1 | 0 -> 0 |

Rejected: tracking several outages per hub (`rejected_v6a_multi_outage.py`): -2.2 ± 3.8, worst 20% 418.3 -> 407.7.
Known limits: relays are never used; some heavy long-distance orders are impossible without them (72/747 in heavy+long maps).
Recon is passive only. If every hub is blocked at once a crash or NFZ hits are still possible ("locked" test: 1 crash, 3 hits in 25 maps, v5 and hold alike).
Plan accuracy (`check_plans.py`): 98% of 2309 trips on the exact predicted tick, minimum landing battery 5.9.

# Stage 6: deliberate recon (v7, current champion)

v7 = v6 + a "last call" scan: deliveries get first chance to pass a zone; 40 ticks before it is lost, one free drone is sent
if the hidden orders are worth the detour, the full trip is safe, and no committed route already passes it.
Public: 637.03 / 601.62 / 663.20 / 571.26 = 604.17 (v6 603.03). All 3 public zones scanned (v6: 2).

| Matched seeds, v7 vs v6 | n | Zones v6 -> v7 | Mean | Worst map | Worst 20% |
|---|---:|---:|---:|---:|---:|
| Ordinary zones, 1100-1109 (fresh) | 30 | 75 -> 88 of 90 | +3.7 ± 1.9 | 298 -> 303 | 306.2 -> 310.0 |
| Hard zones, 1100-1109 (fresh) | 30 | 29 -> 76 of 90 | +14.8 ± 3.8 | 293 -> 292 | 301.6 -> 311.6 |
| Other map kinds, 1200-1203 | 18 | 15 -> 17 of 18 | +1.0 ± 0.9 | 476 -> 480 | 491.9 -> 493.6 |
| Hard zones + severe storms, 1300-1307 | 24 | 20 -> 69 of 72 | +4.2 ± 5.1 | 235 -> 265 | 259.3 -> 274.6 |

Tuning (seeds 1000-1004 / 1010-1014): scanning at the first chance -5.7 ± 4.2 / +11.0 ± 5.0; RECON_LAST 20: -1.2 / +9.8; 40: +3.9 / +19.4; 70: -2.2 / +11.0.
The one crash in the storm set is identical in v6 and v7 (E_recon+ 1300, D01_H, no scan involved).
