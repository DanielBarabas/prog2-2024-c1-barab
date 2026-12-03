# 2026-12-03

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     6.31699  |       1e-06    |   0.301195 |
| k-d_tree_polars      |     0.389376 |       0.436836 |   0.378245 |
| barab-szabi-1        |     0.390806 |       0.376258 |   0.380397 |
| Bori_Aron_solution-1 |     4.09189  |       0.449418 |   0.421277 |
| barab-szabi-2        |     0.42041  |       0.4708   |   0.423088 |
| k-d_tree_pandas      |     0.411961 |       0.361703 |   0.504352 |
| k-d_tree_sklearn     |    10.5107   |       1.127    |   1.06008  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.43646  |       0.448637 |   0.391711 |
| barab-szabi-1        |     0.409062 |       0.405091 |   0.409457 |
| k-d_tree_pandas      |     0.37962  |       0.338807 |   0.479188 |
| Bori_Aron_solution-1 |     0.388879 |       0.487899 |   0.497362 |
| k-d_tree_polars      |     0.403561 |       0.397427 |   0.507743 |
| k-d_tree_sklearn     |     0.40173  |       0.923414 |   0.993337 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.399371 |       0.399025 |   0.383527 |
| k-d_tree_polars      |     0.379689 |       0.40841  |   0.392262 |
| barab-szabi-1        |     0.371707 |       0.398092 |   0.417443 |
| Bori_Aron_solution-1 |     0.40196  |       0.529816 |   0.512459 |
| k-d_tree_pandas      |     0.394535 |       0.371081 |   0.536308 |
| k-d_tree_sklearn     |     0.422084 |       0.979397 |   0.945681 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.385562 |       0.445233 |   0.457257 |
| Bori_Aron_solution-1 |     0.38401  |       0.695713 |   0.484296 |
| k-d_tree_polars      |     0.401241 |       0.513343 |   0.497248 |
| barab-szabi-1        |     0.413119 |       0.528291 |   0.515485 |
| k-d_tree_pandas      |     0.396549 |       0.44087  |   0.699616 |
| k-d_tree_sklearn     |     0.387837 |       1.11174  |   0.98524  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.400343 |       0.706504 |   0.491863 |
| Bori_Aron_solution-1 |     0.392305 |       1.33027  |   0.558784 |
| k-d_tree_polars      |     0.404677 |       0.929523 |   0.872146 |
| barab-szabi-1        |     0.389247 |       0.821033 |   0.881914 |
| k-d_tree_pandas      |     0.415412 |       0.692536 |   1.0673   |
| k-d_tree_sklearn     |     0.403039 |       1.97873  |   1.11263  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.386746 |        5.31162 |   0.805518 |
| Bori_Aron_solution-1 |     0.399977 |        9.71864 |   0.938513 |
| k-d_tree_sklearn     |     0.366274 |       16.5622  |   1.15181  |
| k-d_tree_polars      |     0.378096 |        4.42775 |   6.54228  |
| barab-szabi-1        |     0.37604  |        4.79533 |   6.8066   |
| k-d_tree_pandas      |     0.405462 |        3.31294 |   6.89287  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.641908 |       240.362  |    4.23467 |
| barab-szabi-2        |     0.732698 |        80.9311 |    4.45249 |
| Bori_Aron_solution-1 |     0.401457 |       197.209  |   47.4088  |