# 2026-12-14

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.87947  |       1e-06    |   0.367251 |
| barab-szabi-2        |     0.465178 |       0.449337 |   0.431465 |
| k-d_tree_polars      |     0.462808 |       0.429336 |   0.45075  |
| barab-szabi-1        |     0.459751 |       0.434537 |   0.457412 |
| Bori_Aron_solution-1 |     4.2873   |       0.544937 |   0.499523 |
| k-d_tree_pandas      |     0.457385 |       0.393154 |   0.562704 |
| k-d_tree_sklearn     |     6.42268  |       1.04222  |   1.08603  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.490566 |       0.458544 |   0.43596  |
| k-d_tree_polars      |     0.479801 |       0.446631 |   0.460874 |
| barab-szabi-1        |     0.482312 |       0.447947 |   0.477052 |
| Bori_Aron_solution-1 |     0.454877 |       0.560546 |   0.56233  |
| k-d_tree_pandas      |     0.467735 |       0.422139 |   0.580345 |
| k-d_tree_sklearn     |     0.467161 |       1.02686  |   1.12825  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.476839 |       0.467642 |   0.455066 |
| barab-szabi-1        |     0.482973 |       0.463738 |   0.496025 |
| Bori_Aron_solution-1 |     0.470039 |       0.615626 |   0.580019 |
| k-d_tree_polars      |     0.485969 |       0.5082   |   0.641821 |
| k-d_tree_pandas      |     0.474186 |       0.437379 |   0.648135 |
| k-d_tree_sklearn     |     0.474559 |       1.11432  |   1.17932  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.456398 |       0.531436 |   0.474777 |
| Bori_Aron_solution-1 |     0.471946 |       0.797642 |   0.57952  |
| barab-szabi-1        |     0.473114 |       0.604347 |   0.60326  |
| k-d_tree_polars      |     0.46651  |       0.597611 |   0.603381 |
| k-d_tree_pandas      |     0.466048 |       0.512189 |   0.766127 |
| k-d_tree_sklearn     |     0.46838  |       1.33154  |   1.16069  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.457859 |       0.783753 |   0.554531 |
| Bori_Aron_solution-1 |     0.475642 |       1.49095  |   0.619324 |
| k-d_tree_polars      |     0.461506 |       0.909325 |   0.953805 |
| barab-szabi-1        |     0.464608 |       0.947722 |   1.0014   |
| k-d_tree_pandas      |     0.459895 |       0.828628 |   1.20355  |
| k-d_tree_sklearn     |     0.468446 |       2.15543  |   1.25945  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.460711 |        5.55906 |   0.935289 |
| Bori_Aron_solution-1 |     0.455407 |       11.4527  |   1.14462  |
| k-d_tree_sklearn     |     0.457867 |       16.962   |   1.39682  |
| k-d_tree_polars      |     0.454521 |        5.3164  |   6.93173  |
| barab-szabi-1        |     0.457562 |        5.26061 |   6.96355  |
| k-d_tree_pandas      |     0.467014 |        4.42167 |   7.29796  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.574934 |        74.8713 |    4.4212  |
| k-d_tree_sklearn     |     0.834008 |       243.262  |    4.99984 |
| Bori_Aron_solution-1 |     0.453091 |       154.106  |   16.5403  |