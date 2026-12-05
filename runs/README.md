# 2026-12-05

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.68923  |       1e-06    |   0.346583 |
| barab-szabi-2        |     0.458177 |       0.437722 |   0.429184 |
| k-d_tree_polars      |     0.464988 |       0.432683 |   0.442735 |
| barab-szabi-1        |     0.481439 |       0.435652 |   0.449826 |
| Bori_Aron_solution-1 |     4.71827  |       0.526236 |   0.491258 |
| k-d_tree_pandas      |     0.465401 |       0.390405 |   0.552831 |
| k-d_tree_sklearn     |     7.31107  |       1.18656  |   1.07948  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.454511 |       0.442316 |   0.429672 |
| k-d_tree_polars      |     0.472099 |       0.444154 |   0.452532 |
| barab-szabi-1        |     0.452415 |       0.418721 |   0.463414 |
| Bori_Aron_solution-1 |     0.460456 |       0.557945 |   0.553252 |
| k-d_tree_pandas      |     0.459188 |       0.392169 |   0.559377 |
| k-d_tree_sklearn     |     0.469323 |       1.03563  |   1.10478  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.45679  |       0.47341  |   0.445011 |
| k-d_tree_polars      |     0.455978 |       0.499569 |   0.464252 |
| barab-szabi-1        |     0.453203 |       0.459086 |   0.482616 |
| Bori_Aron_solution-1 |     0.453867 |       0.600299 |   0.553931 |
| k-d_tree_pandas      |     0.459423 |       0.433518 |   0.612848 |
| k-d_tree_sklearn     |     0.464696 |       1.04983  |   1.12501  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.456847 |       0.522744 |   0.467221 |
| Bori_Aron_solution-1 |     0.447313 |       0.786305 |   0.5672   |
| k-d_tree_polars      |     0.458144 |       0.591386 |   0.585524 |
| barab-szabi-1        |     0.458049 |       0.593551 |   0.589188 |
| k-d_tree_pandas      |     0.456687 |       0.507612 |   0.736775 |
| k-d_tree_sklearn     |     0.459576 |       1.30561  |   1.18934  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.453289 |       0.765892 |   0.552811 |
| Bori_Aron_solution-1 |     0.450192 |       1.47177  |   0.628667 |
| k-d_tree_polars      |     0.453904 |       0.932028 |   0.94282  |
| barab-szabi-1        |     0.452862 |       0.957097 |   0.985507 |
| k-d_tree_pandas      |     0.457647 |       0.823397 |   1.1954   |
| k-d_tree_sklearn     |     0.456181 |       2.13851  |   1.24914  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.457306 |        5.60927 |   0.949722 |
| Bori_Aron_solution-1 |     0.454761 |       11.5476  |   1.1418   |
| k-d_tree_sklearn     |     0.461982 |       16.8453  |   1.38411  |
| barab-szabi-1        |     0.459917 |        5.32046 |   7.11647  |
| k-d_tree_polars      |     0.457451 |        5.28839 |   7.14605  |
| k-d_tree_pandas      |     0.457811 |        4.40246 |   7.33165  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.620937 |       246.163  |    4.51759 |
| barab-szabi-2        |     0.542593 |        80.4329 |    4.84685 |
| Bori_Aron_solution-1 |     0.45035  |       159.204  |   16.1595  |