# 2026-12-19

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     6.62646  |       1e-06    |   0.342591 |
| barab-szabi-2        |     9.58972  |       0.449546 |   0.401067 |
| k-d_tree_polars      |     0.409003 |       0.388645 |   0.413708 |
| barab-szabi-1        |     0.419027 |       0.400159 |   0.436315 |
| Bori_Aron_solution-1 |     0.406261 |       0.50735  |   0.515213 |
| k-d_tree_pandas      |     0.436574 |       0.372052 |   0.521365 |
| k-d_tree_sklearn     |     2.52681  |       0.97408  |   1.03405  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.412289 |       0.410805 |   0.402093 |
| k-d_tree_polars      |     0.407954 |       0.399419 |   0.416889 |
| barab-szabi-1        |     0.408614 |       0.410066 |   0.429785 |
| k-d_tree_pandas      |     0.405845 |       0.378347 |   0.518526 |
| Bori_Aron_solution-1 |     0.402357 |       0.523297 |   0.519157 |
| k-d_tree_sklearn     |     0.406337 |       0.915961 |   0.973469 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.41208  |       0.426587 |   0.414191 |
| k-d_tree_polars      |     0.403879 |       0.427964 |   0.46387  |
| barab-szabi-1        |     0.415292 |       0.466462 |   0.506145 |
| Bori_Aron_solution-1 |     0.399359 |       0.583217 |   0.520449 |
| k-d_tree_pandas      |     0.420168 |       0.388542 |   0.550487 |
| k-d_tree_sklearn     |     0.40983  |       0.958514 |   0.997727 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.404496 |       0.491609 |   0.451524 |
| k-d_tree_polars      |     0.406626 |       0.537917 |   0.516448 |
| Bori_Aron_solution-1 |     0.394343 |       0.70968  |   0.522072 |
| barab-szabi-1        |     0.397727 |       0.552314 |   0.528449 |
| k-d_tree_pandas      |     0.413043 |       0.465359 |   0.655959 |
| k-d_tree_sklearn     |     0.418373 |       1.18968  |   1.01701  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.41037  |       0.753711 |   0.497939 |
| Bori_Aron_solution-1 |     0.398484 |       1.32877  |   0.576556 |
| k-d_tree_polars      |     0.405963 |       0.889102 |   0.847347 |
| barab-szabi-1        |     0.403278 |       0.895702 |   0.883005 |
| k-d_tree_pandas      |     0.406474 |       0.718881 |   1.05129  |
| k-d_tree_sklearn     |     0.4061   |       2.03344  |   1.11757  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.396917 |        4.69008 |   0.760171 |
| Bori_Aron_solution-1 |     0.409526 |        9.7046  |   1.02779  |
| k-d_tree_sklearn     |     0.424675 |       15.0539  |   1.27376  |
| k-d_tree_polars      |     0.406483 |        5.14866 |   6.03967  |
| barab-szabi-1        |     0.408788 |        5.29162 |   6.04016  |
| k-d_tree_pandas      |     0.420413 |        3.73036 |   6.42806  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.400733 |        66.8007 |    3.40788 |
| k-d_tree_sklearn     |     0.417983 |       179.803  |    3.78486 |
| Bori_Aron_solution-1 |     0.398363 |       144.447  |   38.6987  |