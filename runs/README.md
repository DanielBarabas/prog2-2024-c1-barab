# 2026-12-24

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     4.8459   |       1e-06    |   0.248694 |
| barab-szabi-2        |     7.67019  |       0.339858 |   0.286462 |
| k-d_tree_polars      |     0.333277 |       0.313532 |   0.316342 |
| barab-szabi-1        |     0.303683 |       0.299844 |   0.32262  |
| k-d_tree_pandas      |     0.310623 |       0.290045 |   0.378729 |
| Bori_Aron_solution-1 |     0.300559 |       0.392513 |   0.403424 |
| k-d_tree_sklearn     |     2.08407  |       0.754716 |   0.740867 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.292845 |       0.328893 |   0.306212 |
| barab-szabi-2        |     0.288455 |       0.297474 |   0.308411 |
| k-d_tree_polars      |     0.296582 |       0.3133   |   0.309538 |
| Bori_Aron_solution-1 |     0.308146 |       0.383407 |   0.383549 |
| k-d_tree_pandas      |     0.29291  |       0.25732  |   0.383841 |
| k-d_tree_sklearn     |     0.289044 |       0.708147 |   0.742028 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.304517 |       0.319614 |   0.311448 |
| barab-szabi-1        |     0.303168 |       0.332404 |   0.343694 |
| k-d_tree_polars      |     0.317757 |       0.337926 |   0.364171 |
| k-d_tree_pandas      |     0.301645 |       0.298086 |   0.456195 |
| Bori_Aron_solution-1 |     0.308957 |       0.460054 |   0.464756 |
| k-d_tree_sklearn     |     0.314598 |       0.862951 |   0.797115 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.308984 |       0.418164 |   0.341596 |
| k-d_tree_polars      |     0.347729 |       0.488294 |   0.393416 |
| barab-szabi-1        |     0.35143  |       0.440331 |   0.433315 |
| Bori_Aron_solution-1 |     0.320446 |       0.658658 |   0.514977 |
| k-d_tree_pandas      |     0.32326  |       0.382875 |   0.550237 |
| k-d_tree_sklearn     |     0.342894 |       1.04288  |   0.862531 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.325037 |       0.585876 |   0.392998 |
| Bori_Aron_solution-1 |     0.318886 |       1.05767  |   0.4857   |
| k-d_tree_polars      |     0.311319 |       0.6238   |   0.683682 |
| barab-szabi-1        |     0.329167 |       0.669897 |   0.728537 |
| k-d_tree_pandas      |     0.326065 |       0.510251 |   0.814696 |
| k-d_tree_sklearn     |     0.316545 |       1.61536  |   0.91421  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.342312 |        4.51797 |   0.802715 |
| Bori_Aron_solution-1 |     0.298562 |        7.43017 |   0.867587 |
| k-d_tree_sklearn     |     0.3982   |       13.8717  |   1.17232  |
| k-d_tree_polars      |     0.34199  |        3.32773 |   4.87682  |
| barab-szabi-1        |     0.394979 |        3.49389 |   4.89005  |
| k-d_tree_pandas      |     0.385502 |        2.49412 |   5.85761  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.363973 |       172.412  |    2.55248 |
| barab-szabi-2        |     0.287133 |        64.3296 |    3.36399 |
| Bori_Aron_solution-1 |     0.349185 |       123.541  |   24.243   |