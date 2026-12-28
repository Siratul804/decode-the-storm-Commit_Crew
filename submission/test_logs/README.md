Raw output of the final tests. Release file sha256 c7ddd8286240a1f777698cbb418378d9cde89c3762699069bd3b8b16beaba306.

104-map comparison against 785f842: `v9_all_kinds_9800` (36 maps, row "any"), `v9_extreme_9800` (24, row "any"),
`v9_hazards_9900` (20, row "v9"), `v9_extreme_9900` (24, row "v9"). "any" is the same rule as v9 behind an experiment switch;
the rows "crit" and "always" are rejected alternatives. Per-map scores were not stored; rerun with:

    python3 experiments/score_lab.py 9900 5 7_hazard,F_hazard+pads,G_all,1_tight 3 v8=experiments/commit_crew_v8_blackout.py v9=commit_crew.py
    python3 experiments/extreme_bench.py 9900 24 3 v8=experiments/commit_crew_v8_blackout.py v9=commit_crew.py

CPU figures were measured with several maps running at once, so they are upper estimates.
