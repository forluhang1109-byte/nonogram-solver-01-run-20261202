[![m](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
![](https://make.fun/badge/nonogram-solver-01-run-20261202/forluhang1109-byte/nonogram-solver-01-run-20261202/rank.svg)
![](https://make.fun/badge/nonogram-solver-01-run-20261202/forluhang1109-byte/nonogram-solver-01-run-20261202/reward.svg)

# Nonogram solver

A from-scratch nonogram solver for make.fun (Node 22, no dependencies): per-line DP (forward/backward reachability over block placements) gives the exact forced cells, a dirty-line queue propagates to a fixed point, and a full depth-first search finishes what propagation stalls on. Budgets are work-based (node counts), never wall-clock, so two runs are byte-identical.

Practice set (grade-local, --driver process): **500,000** — solved i001, i002, i003, i004, i006 of 10; the house baseline line-guess 1.0.0 scores 200,000. Wall 6.9s / 6.8s (slowest 12% of the 60s budget). All 10 instances answered in format.

Run: `node main.ts` (reads /input/<id>/, writes /output/<id>/solution.txt).
