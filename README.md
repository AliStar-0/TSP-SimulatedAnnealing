# Simulated Annealing for the TSP

A short Python program that solves the Travelling Salesman Problem (TSP) with simulated annealing. It reads TSPLIB `.tsp` files and needs no extra libraries.

## How to run

```
python sa_tsp.py data/eil51.tsp        # seed 0
python sa_tsp.py data/eil51.tsp 3      # seed 3
```

It prints the distance type, the number of cities, the best tour length, the run time and the tour (cities numbered from 1).

## Supported files

TSPLIB files with `EDGE_WEIGHT_TYPE` of `EUC_2D` (berlin52, kroA100, ch150), `ATT` (att48) or `GEO` (burma14, ali535).

## How it works

1. **Start:** a nearest-neighbour tour from a random city.
2. **Move:** 2-opt, which reverses a part of the tour. The length change is computed from 4 edges only.
3. **Accept:** a better move is always accepted. A worse move is accepted with probability `exp(-delta / T)`.
4. **Cooling:** `T = alpha * T` after every chain, until `T` drops to `T0 * 1e-4`.

## Default parameters

| Parameter | Value | Meaning |
|---|---|---|
| `alpha` | 0.98 | cooling rate |
| `chain_factor` | 100 | moves per temperature = 100 × n |
| `p0` | 0.8 | starting chance of accepting an average worse move (sets T0) |

## Results (10 runs each)

| Instance | Optimum | Best | Mean | Gap of mean |
|---|---|---|---|---|
| eil51 | 426 | 426 | 427.6 | 0.38% |
| berlin52 | 7542 | 7542 | 7542 | 0.00% |
| st70 | 675 | 679 | 682.3 | 1.08% |
| eil76 | 538 | 538 | 545.8 | 1.45% |
| kroA100 | 21282 | 21282 | 21364.7 | 0.39% |
| ch150 | 6528 | 6549 | 6612.9 | 1.30% |

Full results are in `benchmark_runs.csv`, `benchmark_summary.csv`, `parameter_study.csv` and `best_tours.json`.


## References
https://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/

