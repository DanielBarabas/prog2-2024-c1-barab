# 2026-12-02

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     5.02287  |       0        |   0.228576 |
| barab-szabi-2        |     0.271553 |       0.297596 |   0.268972 |
| barab-szabi-1        |     0.282133 |       0.286732 |   0.282674 |
| k-d_tree_polars      |     0.280967 |       0.299656 |   0.303483 |
| Bori_Aron_solution-1 |     3.0288   |       0.352217 |   0.308484 |
| k-d_tree_pandas      |     0.280841 |       0.277168 |   0.364847 |
| k-d_tree_sklearn     |     5.41821  |       0.706982 |   0.715035 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_polars      |     0.282533 |       0.309571 |   0.289502 |
| barab-szabi-1        |     0.277506 |       0.302397 |   0.301567 |
| barab-szabi-2        |     0.2699   |       0.303604 |   0.31525  |
| Bori_Aron_solution-1 |     0.288001 |       0.41353  |   0.397817 |
| k-d_tree_pandas      |     0.315094 |       0.274626 |   0.480419 |
| k-d_tree_sklearn     |     0.293287 |       0.69417  |   0.717014 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_polars      |     0.284549 |       0.317637 |   0.30272  |
| barab-szabi-1        |     0.271763 |       0.298417 |   0.304935 |
| barab-szabi-2        |     0.287471 |       0.305873 |   0.308055 |
| Bori_Aron_solution-1 |     0.269577 |       0.395624 |   0.377763 |
| k-d_tree_pandas      |     0.28104  |       0.270678 |   0.380343 |
| k-d_tree_sklearn     |     0.287651 |       0.710497 |   0.732943 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.284408 |       0.340786 |   0.312797 |
| k-d_tree_polars      |     0.279264 |       0.384078 |   0.373165 |
| barab-szabi-1        |     0.285215 |       0.355232 |   0.387302 |
| Bori_Aron_solution-1 |     0.268647 |       0.508195 |   0.393551 |
| k-d_tree_pandas      |     0.288342 |       0.311805 |   0.454781 |
| k-d_tree_sklearn     |     0.289041 |       0.854836 |   0.76025  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.282999 |       0.520245 |   0.385534 |
| Bori_Aron_solution-1 |     0.288116 |       0.929873 |   0.436269 |
| k-d_tree_polars      |     0.284676 |       0.624121 |   0.592891 |
| barab-szabi-1        |     0.280096 |       0.607271 |   0.629321 |
| k-d_tree_pandas      |     0.280853 |       0.467916 |   0.730506 |
| k-d_tree_sklearn     |     0.281418 |       1.38321  |   0.756726 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.270727 |        3.85405 |   0.638131 |
| Bori_Aron_solution-1 |     0.284436 |        6.95606 |   0.73578  |
| k-d_tree_sklearn     |     0.277162 |       11.9738  |   0.882334 |
| k-d_tree_polars      |     0.293916 |        3.20911 |   4.83169  |
| barab-szabi-1        |     0.274858 |        3.28903 |   4.94229  |
| k-d_tree_pandas      |     0.278396 |        2.18798 |   5.13591  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.442288 |        161.407 |    2.77373 |
| barab-szabi-2        |     0.424323 |         60.27  |    3.39069 |
| Bori_Aron_solution-1 |     0.277635 |        124.236 |   20.8274  |