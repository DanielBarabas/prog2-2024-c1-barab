# 2027-01-01

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     5.17008  |       1e-06    |   0.221364 |
| k-d_tree_polars      |     0.273762 |       0.272817 |   0.278521 |
| barab-szabi-2        |     0.274732 |       0.28155  |   0.281208 |
| barab-szabi-1        |     0.307283 |       0.311626 |   0.323838 |
| k-d_tree_pandas      |     0.278228 |       0.247266 |   0.355717 |
| Bori_Aron_solution-1 |     0.289658 |       0.412918 |   0.378534 |
| k-d_tree_sklearn     |     8.04483  |       0.704133 |   0.703597 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.264663 |       0.289023 |   0.29066  |
| k-d_tree_polars      |     0.278088 |       0.280226 |   0.297954 |
| barab-szabi-2        |     0.273154 |       0.31988  |   0.341535 |
| k-d_tree_pandas      |     0.34223  |       0.255537 |   0.372485 |
| Bori_Aron_solution-1 |     0.27912  |       0.427554 |   0.421585 |
| k-d_tree_sklearn     |     0.273276 |       0.678665 |   0.769614 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.276321 |       0.302711 |   0.303259 |
| barab-szabi-2        |     0.286107 |       0.306834 |   0.303279 |
| k-d_tree_polars      |     0.280175 |       0.301797 |   0.317659 |
| Bori_Aron_solution-1 |     0.273475 |       0.482971 |   0.381115 |
| k-d_tree_pandas      |     0.277708 |       0.273335 |   0.390545 |
| k-d_tree_sklearn     |     0.297797 |       0.749608 |   0.740937 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.285903 |       0.331712 |   0.304368 |
| k-d_tree_polars      |     0.276206 |       0.371648 |   0.355315 |
| barab-szabi-1        |     0.27193  |       0.364932 |   0.357213 |
| k-d_tree_pandas      |     0.268674 |       0.304643 |   0.444782 |
| Bori_Aron_solution-1 |     0.271648 |       0.598285 |   0.498744 |
| k-d_tree_sklearn     |     0.288036 |       0.808653 |   0.714447 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.268465 |       0.525399 |   0.342612 |
| Bori_Aron_solution-1 |     0.311103 |       1.02454  |   0.485503 |
| barab-szabi-1        |     0.413682 |       0.627749 |   0.685417 |
| k-d_tree_polars      |     0.333991 |       0.679922 |   0.711018 |
| k-d_tree_sklearn     |     0.392008 |       1.34131  |   0.778464 |
| k-d_tree_pandas      |     0.26882  |       0.504734 |   0.845113 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.293623 |        4.04096 |   0.633489 |
| Bori_Aron_solution-1 |     0.282826 |        6.90262 |   0.82578  |
| k-d_tree_sklearn     |     0.352619 |       11.515   |   0.992539 |
| k-d_tree_polars      |     0.329616 |        3.45331 |   4.6485   |
| barab-szabi-1        |     0.2809   |        3.32857 |   4.67653  |
| k-d_tree_pandas      |     0.309598 |        2.22788 |   5.37393  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.288513 |       166.439  |    2.31656 |
| barab-szabi-2        |     0.280188 |        60.4251 |    2.97265 |
| Bori_Aron_solution-1 |     0.302078 |       118.21   |   19.6983  |