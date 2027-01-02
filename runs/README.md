# 2027-01-02

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     5.25375  |       1e-06    |   0.239556 |
| k-d_tree_polars      |     0.309038 |       0.304654 |   0.339996 |
| barab-szabi-1        |     0.307738 |       0.338709 |   0.343357 |
| barab-szabi-2        |     0.332592 |       0.361038 |   0.37146  |
| k-d_tree_pandas      |     0.344053 |       0.299311 |   0.411858 |
| Bori_Aron_solution-1 |     0.313162 |       0.410059 |   0.462003 |
| k-d_tree_sklearn     |     9.28523  |       0.800917 |   0.891448 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.338777 |       0.355933 |   0.309125 |
| k-d_tree_polars      |     0.306275 |       0.335788 |   0.343572 |
| barab-szabi-1        |     0.319932 |       0.382258 |   0.354854 |
| Bori_Aron_solution-1 |     0.36007  |       0.403567 |   0.409999 |
| k-d_tree_pandas      |     0.316128 |       0.297967 |   0.410251 |
| k-d_tree_sklearn     |     0.327289 |       0.80828  |   0.879658 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.310372 |       0.338474 |   0.329367 |
| barab-szabi-1        |     0.306924 |       0.33654  |   0.334934 |
| k-d_tree_polars      |     0.318408 |       0.328979 |   0.336132 |
| Bori_Aron_solution-1 |     0.301485 |       0.441809 |   0.417463 |
| k-d_tree_pandas      |     0.299904 |       0.294204 |   0.444137 |
| k-d_tree_sklearn     |     0.312033 |       0.787412 |   0.78462  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.306733 |       0.367723 |   0.325326 |
| barab-szabi-1        |     0.320103 |       0.386951 |   0.402997 |
| k-d_tree_polars      |     0.307807 |       0.393624 |   0.412861 |
| Bori_Aron_solution-1 |     0.299636 |       0.584488 |   0.444879 |
| k-d_tree_pandas      |     0.295005 |       0.342797 |   0.476257 |
| k-d_tree_sklearn     |     0.307347 |       0.944973 |   0.855076 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.294874 |       0.544252 |   0.402351 |
| Bori_Aron_solution-1 |     0.347389 |       1.03103  |   0.481524 |
| barab-szabi-1        |     0.354315 |       0.622538 |   0.722614 |
| k-d_tree_pandas      |     0.34642  |       0.496784 |   0.794724 |
| k-d_tree_polars      |     0.311451 |       0.68103  |   0.815161 |
| k-d_tree_sklearn     |     0.3735   |       1.41558  |   0.826374 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.323971 |        4.44036 |   0.738099 |
| Bori_Aron_solution-1 |     0.318201 |        7.49953 |   0.869911 |
| k-d_tree_sklearn     |     0.315801 |       13.3043  |   0.997714 |
| barab-szabi-1        |     0.313068 |        3.49149 |   5.21991  |
| k-d_tree_polars      |     0.337931 |        3.50754 |   5.50978  |
| k-d_tree_pandas      |     0.339701 |        2.38636 |   5.68233  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.289726 |        166.124 |    2.38284 |
| barab-szabi-2        |     0.298149 |         61.07  |    3.27853 |
| Bori_Aron_solution-1 |     0.328305 |        123.056 |   19.9736  |