# 2026-12-15

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     4.76334  |       0        |   0.208379 |
| barab-szabi-1        |     0.264798 |       0.26791  |   0.27798  |
| k-d_tree_polars      |     0.270764 |       0.25744  |   0.279789 |
| Bori_Aron_solution-1 |     3.47046  |       0.335636 |   0.303388 |
| barab-szabi-2        |     0.288095 |       0.287663 |   0.318417 |
| k-d_tree_pandas      |     0.267012 |       0.237177 |   0.344219 |
| k-d_tree_sklearn     |     5.35145  |       0.868649 |   0.678255 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_polars      |     0.263285 |       0.265288 |   0.275447 |
| barab-szabi-2        |     0.271283 |       0.27499  |   0.279279 |
| barab-szabi-1        |     0.262256 |       0.271171 |   0.288661 |
| Bori_Aron_solution-1 |     0.260394 |       0.342588 |   0.332123 |
| k-d_tree_pandas      |     0.266375 |       0.238985 |   0.339245 |
| k-d_tree_sklearn     |     0.26604  |       0.637437 |   0.668073 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.259461 |       0.288779 |   0.268413 |
| barab-szabi-1        |     0.262346 |       0.287465 |   0.292661 |
| k-d_tree_polars      |     0.264487 |       0.286412 |   0.297369 |
| Bori_Aron_solution-1 |     0.260237 |       0.365135 |   0.342765 |
| k-d_tree_pandas      |     0.264005 |       0.248457 |   0.363809 |
| k-d_tree_sklearn     |     0.261309 |       0.653428 |   0.672793 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.278373 |       0.332914 |   0.290082 |
| k-d_tree_polars      |     0.261722 |       0.352949 |   0.352774 |
| Bori_Aron_solution-1 |     0.259806 |       0.484591 |   0.35655  |
| barab-szabi-1        |     0.262259 |       0.353804 |   0.359851 |
| k-d_tree_pandas      |     0.268135 |       0.301954 |   0.426822 |
| k-d_tree_sklearn     |     0.283753 |       0.789358 |   0.700099 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.265451 |       0.51332  |   0.331057 |
| Bori_Aron_solution-1 |     0.25904  |       0.867522 |   0.385116 |
| k-d_tree_polars      |     0.263773 |       0.520341 |   0.581031 |
| barab-szabi-1        |     0.265914 |       0.525353 |   0.599257 |
| k-d_tree_pandas      |     0.264292 |       0.4499   |   0.685574 |
| k-d_tree_sklearn     |     0.271863 |       1.25788  |   0.747974 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.259283 |        3.43941 |   0.590047 |
| Bori_Aron_solution-1 |     0.260467 |        6.84916 |   0.748988 |
| k-d_tree_sklearn     |     0.271367 |       10.5182  |   0.927822 |
| k-d_tree_polars      |     0.26463  |        3.21635 |   4.41681  |
| k-d_tree_pandas      |     0.260236 |        2.13903 |   4.58433  |
| barab-szabi-1        |     0.260664 |        3.29648 |   4.62401  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.556567 |        159.885 |    2.78807 |
| barab-szabi-2        |     0.413612 |         60.761 |    3.28379 |
| Bori_Aron_solution-1 |     0.271338 |        127.741 |   19.6885  |