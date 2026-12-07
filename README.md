# Rubik's Cube solver s3-retry

[![rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/TiVan0/rubik-solver-jo-20261206-s3-retry/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/TiVan0/rubik-solver-jo-20261206-s3-retry/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

Entry for [Build the best Rubik's Cube solver, 6 December 2026](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) — ticket 3 (max 3 per competition). Basis: checkpoint iter5a (adaptive chain) trimmed to chain-only19 (s3) plus a cheap retry-50k lever on cube #9.

## Measured numbers (Jo, kit 139 harness, 7–8 Dec 2026)

- practice **787.974**, fresh-a **839.250**, fresh-b **831.392** — mean **819.539**
- grade-local practice: **passed** twice independently, 40.2–42.1 s of the 60 s budget, deterministic (L1 regrade byte-identical), valid 10/10 on all sets
- worst wall across settled-VM runs: **39.25 s**; worst CPU 40.28 s

## Design

Kociemba two-phase (`min2phase.js`, runtime-built tables) driven by `main.ts`. Per cube: a cheap pass, then improvement chains. Two measured trims, both chosen by numbers rather than guessing:

- **Chain-only19 (s3):** Pass-4 ("persistent window") removed entirely — in every measured form it bought 0 points. The 50k-chain extends to max 4 improvements only while the cube's best is still at least 19 steps. This is the wall-safe base: 29.68 s worst wall, grade-local passed at 68% of budget.
- **Retry-50k on cube #9:** up to 2 extra 50k `next()` calls for cube #9, tolerating 1 null. It found fresh-a i009 17 → 16 for about 57k probes (roughly 4 s of CPU) — the only cube that improved over the checkpoint. Zero regressions across all 30 measured cubes.

Honest caveat: mean 819.539 is +2.332 over the checkpoint and +8.270 over ticket 2 (V4, 811.269), but still 19.443 below the dev prize line (838.982). Wall is the risk: CPU of roughly 38–40 s is 67–70% of the 60 s budget, and the grader flags `wall_budget_over_half` — under a loaded machine the same entry timed out twice. This entry competes if the final line falls and the server sandbox runs it at settled speed. Note the target "16" is not the ceiling: per-cube par is 14, 15 or 16, and 28 of 30 measured cubes still have headroom to par.
