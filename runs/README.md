# 2026-12-29

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     5.84814  |       1e-06    |   0.280337 |
| barab-szabi-2        |     7.63579  |       0.430436 |   0.327542 |
| k-d_tree_polars      |     0.363487 |       0.348284 |   0.426311 |
| barab-szabi-1        |     0.362556 |       0.371014 |   0.445539 |
| k-d_tree_pandas      |     0.35268  |       0.3234   |   0.450404 |
| Bori_Aron_solution-1 |     0.355496 |       0.453978 |   0.458896 |
| k-d_tree_sklearn     |     2.52544  |       0.792782 |   0.856882 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.35487  |       0.344857 |   0.35073  |
| barab-szabi-1        |     0.356184 |       0.35154  |   0.35399  |
| k-d_tree_polars      |     0.348107 |       0.348492 |   0.357716 |
| Bori_Aron_solution-1 |     0.348932 |       0.439499 |   0.433637 |
| k-d_tree_pandas      |     0.355156 |       0.326793 |   0.438783 |
| k-d_tree_sklearn     |     0.356943 |       0.796154 |   0.866004 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.346227 |       0.374234 |   0.348806 |
| barab-szabi-1        |     0.351946 |       0.387163 |   0.386584 |
| k-d_tree_polars      |     0.344496 |       0.374268 |   0.396897 |
| Bori_Aron_solution-1 |     0.3484   |       0.476585 |   0.4419   |
| k-d_tree_pandas      |     0.357862 |       0.344545 |   0.482468 |
| k-d_tree_sklearn     |     0.353975 |       0.855599 |   0.869334 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.350323 |       0.425116 |   0.393233 |
| k-d_tree_polars      |     0.351381 |       0.469867 |   0.443906 |
| barab-szabi-1        |     0.355963 |       0.469795 |   0.447497 |
| Bori_Aron_solution-1 |     0.338959 |       0.617565 |   0.456513 |
| k-d_tree_pandas      |     0.35608  |       0.408408 |   0.5797   |
| k-d_tree_sklearn     |     0.363137 |       1.05015  |   1.01286  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.340041 |       0.642531 |   0.445725 |
| Bori_Aron_solution-1 |     0.352579 |       1.14145  |   0.517864 |
| k-d_tree_polars      |     0.357059 |       0.7739   |   0.745574 |
| barab-szabi-1        |     0.35691  |       0.780721 |   0.794571 |
| k-d_tree_pandas      |     0.351737 |       0.62152  |   0.927562 |
| k-d_tree_sklearn     |     0.354749 |       1.70699  |   0.973783 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.355412 |        4.25129 |   0.710983 |
| Bori_Aron_solution-1 |     0.351939 |        8.80387 |   0.969846 |
| k-d_tree_sklearn     |     0.350086 |       12.793   |   1.08089  |
| k-d_tree_polars      |     0.354882 |        4.4781  |   5.66872  |
| barab-szabi-1        |     0.354228 |        4.49654 |   5.7362   |
| k-d_tree_pandas      |     0.341499 |        3.1125  |   6.19993  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.356211 |       174.075  |    3.54117 |
| barab-szabi-2        |     0.353736 |        68.4426 |    3.63443 |
| Bori_Aron_solution-1 |     0.337387 |       144.718  |   24.38    |