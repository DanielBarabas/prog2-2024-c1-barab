# 2026-12-17

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     6.29714  |       0        |   0.276116 |
| barab-szabi-2        |     0.348169 |       0.340644 |   0.338392 |
| barab-szabi-1        |     0.361479 |       0.337794 |   0.349146 |
| k-d_tree_polars      |     0.347863 |       0.329931 |   0.362289 |
| Bori_Aron_solution-1 |     4.55022  |       0.409914 |   0.382955 |
| k-d_tree_pandas      |     0.350166 |       0.307569 |   0.430118 |
| k-d_tree_sklearn     |     8.41047  |       0.951387 |   0.835806 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.349695 |       0.342143 |   0.334573 |
| k-d_tree_polars      |     0.354697 |       0.334476 |   0.356965 |
| barab-szabi-1        |     0.355784 |       0.334879 |   0.366807 |
| k-d_tree_pandas      |     0.350737 |       0.315744 |   0.435757 |
| Bori_Aron_solution-1 |     0.357634 |       0.459762 |   0.436305 |
| k-d_tree_sklearn     |     0.356567 |       0.794152 |   0.843063 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.349746 |       0.359005 |   0.349829 |
| barab-szabi-1        |     0.353368 |       0.36466  |   0.36648  |
| k-d_tree_polars      |     0.356832 |       0.360359 |   0.37371  |
| Bori_Aron_solution-1 |     0.344874 |       0.462839 |   0.4337   |
| k-d_tree_pandas      |     0.356701 |       0.325643 |   0.467267 |
| k-d_tree_sklearn     |     0.354737 |       0.837574 |   0.858768 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.352204 |       0.419515 |   0.37392  |
| k-d_tree_polars      |     0.351123 |       0.452154 |   0.440907 |
| Bori_Aron_solution-1 |     0.347443 |       0.629477 |   0.442939 |
| barab-szabi-1        |     0.351519 |       0.452758 |   0.457702 |
| k-d_tree_pandas      |     0.350813 |       0.394842 |   0.570699 |
| k-d_tree_sklearn     |     0.35644  |       1.02181  |   0.916139 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.348129 |       0.642855 |   0.426712 |
| Bori_Aron_solution-1 |     0.345483 |       1.17599  |   0.488811 |
| k-d_tree_polars      |     0.355366 |       0.783862 |   0.783141 |
| barab-szabi-1        |     0.353628 |       0.763199 |   0.809941 |
| k-d_tree_sklearn     |     0.353632 |       1.66134  |   0.934625 |
| k-d_tree_pandas      |     0.354173 |       0.612085 |   0.939127 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.351094 |        4.66015 |   0.709087 |
| Bori_Aron_solution-1 |     0.34612  |        9.24079 |   0.905674 |
| k-d_tree_sklearn     |     0.352089 |       14.1019  |   1.04133  |
| k-d_tree_polars      |     0.352231 |        4.41655 |   6.01054  |
| barab-szabi-1        |     0.347591 |        4.61036 |   6.06483  |
| k-d_tree_pandas      |     0.350927 |        3.1896  |   6.41284  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     1.04176  |        69.9619 |    3.56592 |
| k-d_tree_sklearn     |     1.03702  |       218.849  |    4.23822 |
| Bori_Aron_solution-1 |     0.346896 |       147.208  |   26.0077  |