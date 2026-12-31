# 2026-12-31

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     6.38302  |       1e-06    |   0.328205 |
| barab-szabi-2        |     9.09831  |       0.437606 |   0.39943  |
| k-d_tree_polars      |     0.417696 |       0.391597 |   0.426035 |
| barab-szabi-1        |     0.41501  |       0.408042 |   0.432245 |
| Bori_Aron_solution-1 |     0.427167 |       0.51614  |   0.521358 |
| k-d_tree_pandas      |     0.42627  |       0.381478 |   0.521428 |
| k-d_tree_sklearn     |     2.59475  |       0.941159 |   0.988358 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.410071 |       0.410302 |   0.40931  |
| k-d_tree_polars      |     0.416933 |       0.414842 |   0.4276   |
| barab-szabi-1        |     0.415831 |       0.410403 |   0.43719  |
| Bori_Aron_solution-1 |     0.408647 |       0.524988 |   0.517035 |
| k-d_tree_pandas      |     0.413043 |       0.377414 |   0.529296 |
| k-d_tree_sklearn     |     0.412691 |       0.926834 |   0.985792 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.411928 |       0.432436 |   0.417305 |
| barab-szabi-1        |     0.426621 |       0.450066 |   0.452482 |
| k-d_tree_polars      |     0.418499 |       0.44248  |   0.45622  |
| Bori_Aron_solution-1 |     0.407239 |       0.561651 |   0.519414 |
| k-d_tree_pandas      |     0.419705 |       0.402902 |   0.570206 |
| k-d_tree_sklearn     |     0.420331 |       0.972511 |   1.02424  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.417642 |       0.515717 |   0.503757 |
| k-d_tree_polars      |     0.408443 |       0.550903 |   0.521032 |
| Bori_Aron_solution-1 |     0.408106 |       0.722896 |   0.528387 |
| barab-szabi-1        |     0.414087 |       0.556068 |   0.551519 |
| k-d_tree_pandas      |     0.415037 |       0.48162  |   0.683878 |
| k-d_tree_sklearn     |     0.422638 |       1.21713  |   1.05676  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.411253 |       0.729673 |   0.503181 |
| Bori_Aron_solution-1 |     0.414394 |       1.33147  |   0.570434 |
| k-d_tree_polars      |     0.411838 |       0.924098 |   0.864657 |
| barab-szabi-1        |     0.418315 |       0.955349 |   0.902308 |
| k-d_tree_pandas      |     0.408287 |       0.734454 |   1.07462  |
| k-d_tree_sklearn     |     0.413213 |       2.07202  |   1.10365  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.41213  |        4.37052 |   0.750889 |
| Bori_Aron_solution-1 |     0.411052 |        9.75774 |   1.06159  |
| k-d_tree_sklearn     |     0.417914 |       13.8723  |   1.25478  |
| k-d_tree_polars      |     0.417954 |        5.17151 |   5.87137  |
| barab-szabi-1        |     0.429243 |        5.42124 |   6.08626  |
| k-d_tree_pandas      |     0.409038 |        3.83041 |   6.63908  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.415665 |        65.5077 |    3.45542 |
| k-d_tree_sklearn     |     0.420151 |       176.094  |    3.82564 |
| Bori_Aron_solution-1 |     0.465928 |       144.12   |   24.6852  |