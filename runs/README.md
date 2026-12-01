# 2026-12-01

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.51907  |       1e-06    |   0.353417 |
| barab-szabi-2        |     0.467506 |       0.442809 |   0.431756 |
| barab-szabi-1        |     0.465528 |       0.438445 |   0.444721 |
| k-d_tree_polars      |     0.48751  |       0.437765 |   0.448076 |
| Bori_Aron_solution-1 |     4.53612  |       0.539875 |   0.501917 |
| k-d_tree_pandas      |     0.468444 |       0.405751 |   0.613579 |
| k-d_tree_sklearn     |     7.14132  |       1.04008  |   1.11239  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.467947 |       0.446875 |   0.437469 |
| barab-szabi-1        |     0.46917  |       0.448231 |   0.465339 |
| k-d_tree_polars      |     0.461002 |       0.450162 |   0.466734 |
| Bori_Aron_solution-1 |     0.461689 |       0.563149 |   0.554438 |
| k-d_tree_pandas      |     0.472142 |       0.402987 |   0.558975 |
| k-d_tree_sklearn     |     0.468023 |       1.01422  |   1.09088  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.460183 |       0.45825  |   0.451855 |
| k-d_tree_polars      |     0.465334 |       0.477384 |   0.481326 |
| barab-szabi-1        |     0.462418 |       0.464239 |   0.487163 |
| Bori_Aron_solution-1 |     0.459496 |       0.599192 |   0.567995 |
| k-d_tree_pandas      |     0.461323 |       0.426604 |   0.604491 |
| k-d_tree_sklearn     |     0.463108 |       1.07504  |   1.12554  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.460929 |       0.534897 |   0.478798 |
| Bori_Aron_solution-1 |     0.455478 |       0.789141 |   0.578497 |
| k-d_tree_polars      |     0.473703 |       0.592128 |   0.590569 |
| barab-szabi-1        |     0.464209 |       0.585861 |   0.597468 |
| k-d_tree_pandas      |     0.461323 |       0.525339 |   0.762754 |
| k-d_tree_sklearn     |     0.490625 |       1.32533  |   1.17114  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.459485 |       0.802269 |   0.555814 |
| Bori_Aron_solution-1 |     0.4575   |       1.49239  |   0.622017 |
| k-d_tree_polars      |     0.467849 |       0.938504 |   0.963832 |
| barab-szabi-1        |     0.461555 |       0.937937 |   1.02001  |
| k-d_tree_pandas      |     0.462516 |       0.819639 |   1.21633  |
| k-d_tree_sklearn     |     0.467535 |       2.19161  |   1.32977  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.471335 |        5.74706 |   0.914603 |
| Bori_Aron_solution-1 |     0.457311 |       11.624   |   1.13151  |
| k-d_tree_sklearn     |     0.463493 |       17.5465  |   1.40856  |
| k-d_tree_polars      |     0.463673 |        5.33642 |   7.16875  |
| barab-szabi-1        |     0.45665  |        5.2956  |   7.25017  |
| k-d_tree_pandas      |     0.462013 |        4.4351  |   7.64068  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.813539 |       243.485  |    4.59399 |
| barab-szabi-2        |     0.552357 |        80.8676 |    4.63494 |
| Bori_Aron_solution-1 |     0.452918 |       157.891  |   22.7058  |