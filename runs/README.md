# 2026-12-20

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.89565  |       1e-06    |   0.358377 |
| barab-szabi-2        |     8.38717  |       0.503176 |   0.443762 |
| k-d_tree_polars      |     0.46131  |       0.417941 |   0.451921 |
| barab-szabi-1        |     0.461373 |       0.424667 |   0.452238 |
| k-d_tree_pandas      |     0.459574 |       0.397804 |   0.549319 |
| Bori_Aron_solution-1 |     0.457321 |       0.557724 |   0.550929 |
| k-d_tree_sklearn     |     3.33835  |       1.05568  |   1.081    |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.456663 |       0.439556 |   0.447591 |
| k-d_tree_polars      |     0.457986 |       0.463458 |   0.456864 |
| barab-szabi-1        |     0.471336 |       0.433551 |   0.465707 |
| Bori_Aron_solution-1 |     0.460144 |       0.561185 |   0.552489 |
| k-d_tree_pandas      |     0.458737 |       0.398258 |   0.556226 |
| k-d_tree_sklearn     |     0.470089 |       1.0203   |   1.08657  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.463187 |       0.464067 |   0.447828 |
| barab-szabi-1        |     0.470726 |       0.523637 |   0.466601 |
| k-d_tree_polars      |     0.475221 |       0.46386  |   0.472055 |
| Bori_Aron_solution-1 |     0.446997 |       0.602506 |   0.553049 |
| k-d_tree_pandas      |     0.455276 |       0.411741 |   0.602348 |
| k-d_tree_sklearn     |     0.462499 |       1.05783  |   1.11796  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.460446 |       0.526783 |   0.483269 |
| Bori_Aron_solution-1 |     0.452926 |       0.78304  |   0.567432 |
| k-d_tree_polars      |     0.456169 |       0.58685  |   0.578383 |
| barab-szabi-1        |     0.460549 |       0.590307 |   0.599272 |
| k-d_tree_pandas      |     0.465326 |       0.511121 |   0.736521 |
| k-d_tree_sklearn     |     0.464879 |       1.31924  |   1.20838  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.455083 |       0.789231 |   0.580063 |
| Bori_Aron_solution-1 |     0.457333 |       1.49822  |   0.624714 |
| k-d_tree_polars      |     0.462522 |       0.950986 |   0.974756 |
| barab-szabi-1        |     0.488846 |       0.961591 |   1.02577  |
| k-d_tree_sklearn     |     0.469908 |       2.15978  |   1.25517  |
| k-d_tree_pandas      |     0.46734  |       0.836295 |   1.26808  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.469465 |        5.78071 |   0.942857 |
| Bori_Aron_solution-1 |     0.45314  |       11.6848  |   1.12655  |
| k-d_tree_sklearn     |     0.482766 |       17.442   |   1.41535  |
| barab-szabi-1        |     0.473043 |        5.26912 |   7.16608  |
| k-d_tree_polars      |     0.454626 |        5.28588 |   7.33274  |
| k-d_tree_pandas      |     0.464482 |        4.47538 |   7.6338   |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.500839 |        248.367 |    4.38221 |
| barab-szabi-2        |     0.487251 |         80.392 |    4.54118 |
| Bori_Aron_solution-1 |     0.484629 |        156.428 |   24.9018  |