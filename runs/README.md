# 2026-12-26

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     6.62988  |       0.323723 |   0.294124 |
| solution-1           |     4.86266  |       0        |   0.302701 |
| k-d_tree_polars      |     0.297742 |       0.328797 |   0.302872 |
| barab-szabi-1        |     0.299975 |       0.316044 |   0.306958 |
| Bori_Aron_solution-1 |     0.306948 |       0.379288 |   0.380229 |
| k-d_tree_pandas      |     0.287792 |       0.260705 |   0.393265 |
| k-d_tree_sklearn     |     2.002    |       0.732477 |   0.765936 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.287128 |       0.319606 |   0.315442 |
| barab-szabi-1        |     0.290736 |       0.29726  |   0.323801 |
| k-d_tree_polars      |     0.291034 |       0.294663 |   0.325309 |
| Bori_Aron_solution-1 |     0.303343 |       0.38897  |   0.372163 |
| k-d_tree_pandas      |     0.285815 |       0.260159 |   0.383224 |
| k-d_tree_sklearn     |     0.288077 |       0.69931  |   0.702887 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.283649 |       0.290678 |   0.305187 |
| barab-szabi-2        |     0.291953 |       0.311253 |   0.308016 |
| k-d_tree_polars      |     0.298049 |       0.317267 |   0.32253  |
| Bori_Aron_solution-1 |     0.2803   |       0.390494 |   0.37828  |
| k-d_tree_pandas      |     0.282314 |       0.262953 |   0.401618 |
| k-d_tree_sklearn     |     0.297164 |       0.764286 |   0.81239  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.28574  |       0.380137 |   0.35021  |
| k-d_tree_polars      |     0.283748 |       0.384568 |   0.363344 |
| barab-szabi-1        |     0.288402 |       0.422659 |   0.396848 |
| Bori_Aron_solution-1 |     0.285132 |       0.509039 |   0.408688 |
| k-d_tree_pandas      |     0.298951 |       0.33245  |   0.471452 |
| k-d_tree_sklearn     |     0.317653 |       0.865165 |   0.794003 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.277316 |       0.531194 |   0.385318 |
| Bori_Aron_solution-1 |     0.289987 |       0.931446 |   0.403699 |
| k-d_tree_polars      |     0.273014 |       0.634973 |   0.618232 |
| barab-szabi-1        |     0.273597 |       0.62414  |   0.663828 |
| k-d_tree_sklearn     |     0.29295  |       1.39229  |   0.758951 |
| k-d_tree_pandas      |     0.275302 |       0.469558 |   0.768245 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.27999  |        3.96534 |   0.65228  |
| Bori_Aron_solution-1 |     0.285029 |        7.21433 |   0.878987 |
| k-d_tree_sklearn     |     0.296371 |       11.9529  |   0.901319 |
| barab-szabi-1        |     0.286758 |        3.36927 |   4.89139  |
| k-d_tree_polars      |     0.308989 |        3.43678 |   4.98911  |
| k-d_tree_pandas      |     0.275989 |        2.17508 |   5.08842  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.296481 |       163.489  |    2.56158 |
| barab-szabi-2        |     0.290626 |        61.6111 |    3.1375  |
| Bori_Aron_solution-1 |     0.316498 |       123.951  |   23.4027  |