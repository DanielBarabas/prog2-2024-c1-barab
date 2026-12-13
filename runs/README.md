# 2026-12-13

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.86449  |       1e-06    |   0.351753 |
| barab-szabi-2        |     0.42555  |       0.426135 |   0.418771 |
| k-d_tree_polars      |     0.425928 |       0.40878  |   0.433165 |
| barab-szabi-1        |     0.437334 |       0.4258   |   0.43834  |
| Bori_Aron_solution-1 |     4.16199  |       0.59695  |   0.47978  |
| k-d_tree_pandas      |     0.423809 |       0.385336 |   0.545024 |
| k-d_tree_sklearn     |     7.32618  |       1.0206   |   1.03527  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.429022 |       0.438694 |   0.420446 |
| barab-szabi-1        |     0.430496 |       0.413726 |   0.441006 |
| k-d_tree_polars      |     0.445155 |       0.433624 |   0.450477 |
| Bori_Aron_solution-1 |     0.41882  |       0.542381 |   0.544575 |
| k-d_tree_pandas      |     0.427409 |       0.392927 |   0.548613 |
| k-d_tree_sklearn     |     0.444444 |       0.98526  |   1.05591  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.432183 |       0.472801 |   0.427103 |
| k-d_tree_polars      |     0.4283   |       0.458391 |   0.468274 |
| barab-szabi-1        |     0.430951 |       0.454036 |   0.483762 |
| Bori_Aron_solution-1 |     0.423888 |       0.581564 |   0.543281 |
| k-d_tree_pandas      |     0.426984 |       0.408445 |   0.583535 |
| k-d_tree_sklearn     |     0.429532 |       1.03514  |   1.10758  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.425751 |       0.512356 |   0.465233 |
| k-d_tree_polars      |     0.426457 |       0.588571 |   0.540066 |
| Bori_Aron_solution-1 |     0.426516 |       0.759672 |   0.560544 |
| barab-szabi-1        |     0.429622 |       0.575638 |   0.566228 |
| k-d_tree_pandas      |     0.428387 |       0.48927  |   0.693522 |
| k-d_tree_sklearn     |     0.428095 |       1.25724  |   1.10895  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.423127 |       0.743319 |   0.529272 |
| Bori_Aron_solution-1 |     0.421453 |       1.37641  |   0.640097 |
| k-d_tree_polars      |     0.420135 |       0.871861 |   0.884439 |
| barab-szabi-1        |     0.424332 |       0.882579 |   0.918329 |
| k-d_tree_pandas      |     0.426256 |       0.740957 |   1.09199  |
| k-d_tree_sklearn     |     0.43529  |       2.06247  |   1.16309  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.416657 |        4.76063 |   0.753927 |
| Bori_Aron_solution-1 |     0.418552 |       10.114   |   1.0823   |
| k-d_tree_sklearn     |     0.426116 |       15.4875  |   1.31636  |
| barab-szabi-1        |     0.412548 |        5.38057 |   6.1116   |
| k-d_tree_polars      |     0.411678 |        5.19495 |   6.14337  |
| k-d_tree_pandas      |     0.41363  |        3.7469  |   6.46851  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.541801 |         65.718 |    3.57829 |
| k-d_tree_sklearn     |     0.762537 |        187.12  |    4.2827  |
| Bori_Aron_solution-1 |     0.406327 |        158.274 |   44.3977  |