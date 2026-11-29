# 2026-11-29

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     5.24535  |       0        |   0.237037 |
| barab-szabi-2        |     0.310745 |       0.325975 |   0.291595 |
| Bori_Aron_solution-1 |     3.40314  |       0.377222 |   0.316046 |
| barab-szabi-1        |     0.309427 |       0.335132 |   0.328257 |
| k-d_tree_polars      |     0.32944  |       0.323633 |   0.328467 |
| k-d_tree_pandas      |     0.314712 |       0.285205 |   0.42008  |
| k-d_tree_sklearn     |     5.76495  |       0.808619 |   0.861907 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.326642 |       0.337012 |   0.321296 |
| barab-szabi-1        |     0.34036  |       0.347565 |   0.356969 |
| Bori_Aron_solution-1 |     0.313047 |       0.405744 |   0.403748 |
| k-d_tree_pandas      |     0.319009 |       0.286859 |   0.41736  |
| k-d_tree_polars      |     0.327087 |       0.334138 |   0.449183 |
| k-d_tree_sklearn     |     0.304193 |       0.769902 |   0.823363 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_polars      |     0.295359 |       0.32936  |   0.335101 |
| barab-szabi-1        |     0.295138 |       0.322438 |   0.336913 |
| barab-szabi-2        |     0.292205 |       0.324458 |   0.337834 |
| k-d_tree_pandas      |     0.314231 |       0.289958 |   0.435302 |
| Bori_Aron_solution-1 |     0.327479 |       0.448871 |   0.476443 |
| k-d_tree_sklearn     |     0.319876 |       0.805361 |   0.753016 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.313308 |       0.385985 |   0.342509 |
| barab-szabi-1        |     0.325611 |       0.389552 |   0.390083 |
| k-d_tree_polars      |     0.3126   |       0.414299 |   0.41352  |
| Bori_Aron_solution-1 |     0.290799 |       0.541694 |   0.443635 |
| k-d_tree_pandas      |     0.298002 |       0.364031 |   0.512617 |
| k-d_tree_sklearn     |     0.309005 |       0.93135  |   0.898892 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.29616  |       0.560404 |   0.430116 |
| Bori_Aron_solution-1 |     0.30651  |       1.03589  |   0.445376 |
| k-d_tree_polars      |     0.303274 |       0.66042  |   0.677786 |
| barab-szabi-1        |     0.30735  |       0.627246 |   0.695456 |
| k-d_tree_pandas      |     0.302163 |       0.510376 |   0.771037 |
| k-d_tree_sklearn     |     0.307803 |       1.59996  |   0.890832 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.294107 |        4.0863  |   0.68546  |
| Bori_Aron_solution-1 |     0.309929 |        7.27371 |   0.795684 |
| k-d_tree_sklearn     |     0.307987 |       12.5506  |   0.943902 |
| k-d_tree_polars      |     0.316188 |        3.51212 |   4.97339  |
| barab-szabi-1        |     0.279514 |        3.33652 |   5.01993  |
| k-d_tree_pandas      |     0.322713 |        2.38157 |   5.36887  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.555739 |       167.553  |    2.5901  |
| barab-szabi-2        |     0.394201 |        62.9915 |    3.46494 |
| Bori_Aron_solution-1 |     0.294177 |       127.875  |   20.8748  |