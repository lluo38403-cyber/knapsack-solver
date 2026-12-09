[![make.fun · u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/lluo38403-cyber/knapsack-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/lluo38403-cyber/knapsack-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

[View this bounty on make.fun](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

# 0/1 Knapsack Blitz — Fastest Exact Solver

Entry for the make.fun bounty
[u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
($2, ranked by CPU time among entries that pass every hidden case).

## Run

Python 3.13, standard library only, no network. One run per test: reads the
batch from `/input/<id>.in` and writes one answer line per case to
`/output/<id>.out`. For local testing: `python3 main.py in out`.

## Method (exact, no heuristics)

1. Drop items heavier than `W` and items of value 0; if nothing is left the
   answer is 0.
2. If all usable items fit (`total weight <= W`), the answer is their total
   value.
3. Deduplicate by weight (best value per weight) and drop dominated items
   (another item weighs no more and is worth no less). Exact: swapping a
   dominated item for its dominator never hurts a solution.
4. Run the cheapest of three exact methods, costed per case:
   - **capacity DP** (`dp[c]` = best value, cost ~ `n*W`),
   - **value DP** (`dp[v]` = least weight, cost ~ `n*V`),
   - **meet-in-the-middle** for `n <= 30` (Pareto fronts + binary search).
   The DPs use tight in-place loops (descending, so no item is used twice);
   the `map`/slice form was measured ~1.5x slower because it allocates two
   fresh W-sized lists per item.

## Files

- `main.py` — the whole solver.
- `LICENSE` — MIT.
