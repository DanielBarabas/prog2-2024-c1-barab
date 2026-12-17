# 2026-12-17

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     6.59789  |       1e-06    |   0.340686 |
| barab-szabi-1        |     0.412612 |       0.391618 |   0.422442 |
| k-d_tree_polars      |     0.422704 |       0.421288 |   0.423062 |
| barab-szabi-2        |     9.50062  |       0.552936 |   0.464908 |
| k-d_tree_pandas      |     0.412173 |       0.370874 |   0.52032  |
| Bori_Aron_solution-1 |     0.405221 |       0.518222 |   0.567944 |
| k-d_tree_sklearn     |     3.70718  |       0.97542  |   1.01     |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.420395 |       0.423131 |   0.414283 |
| barab-szabi-1        |     0.418334 |       0.411596 |   0.426627 |
| k-d_tree_polars      |     0.433011 |       0.407299 |   0.437544 |
| Bori_Aron_solution-1 |     0.415633 |       0.534915 |   0.536597 |
| k-d_tree_pandas      |     0.422148 |       0.386062 |   0.537377 |
| k-d_tree_sklearn     |     0.424675 |       0.955643 |   1.02126  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.410936 |       0.431391 |   0.424684 |
| barab-szabi-1        |     0.415579 |       0.436984 |   0.453956 |
| k-d_tree_polars      |     0.424565 |       0.473065 |   0.460066 |
| Bori_Aron_solution-1 |     0.412734 |       0.570546 |   0.55959  |
| k-d_tree_pandas      |     0.416561 |       0.398363 |   0.564165 |
| k-d_tree_sklearn     |     0.414192 |       1.0163   |   1.02435  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.429962 |       0.492468 |   0.448538 |
| k-d_tree_polars      |     0.422674 |       0.571566 |   0.535192 |
| barab-szabi-1        |     0.412375 |       0.564035 |   0.539536 |
| Bori_Aron_solution-1 |     0.407223 |       0.729336 |   0.54566  |
| k-d_tree_pandas      |     0.410964 |       0.476127 |   0.676995 |
| k-d_tree_sklearn     |     0.415089 |       1.218    |   1.05724  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.423792 |       0.749969 |   0.522311 |
| Bori_Aron_solution-1 |     0.41706  |       1.35948  |   0.597424 |
| k-d_tree_polars      |     0.420441 |       0.920982 |   0.859718 |
| barab-szabi-1        |     0.416612 |       0.90986  |   0.919492 |
| k-d_tree_pandas      |     0.420038 |       0.738311 |   1.08945  |
| k-d_tree_sklearn     |     0.422148 |       2.10948  |   1.14064  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.418529 |        4.91975 |   0.768052 |
| Bori_Aron_solution-1 |     0.408459 |       10.0705  |   1.06311  |
| k-d_tree_sklearn     |     0.42779  |       16.2868  |   1.30421  |
| barab-szabi-1        |     0.416571 |        5.24101 |   6.33653  |
| k-d_tree_polars      |     0.417032 |        5.25848 |   6.47168  |
| k-d_tree_pandas      |     0.421156 |        3.75397 |   6.66556  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.42169  |        67.7615 |    3.41864 |
| k-d_tree_sklearn     |     0.428205 |       184.955  |    3.92385 |
| Bori_Aron_solution-1 |     0.421344 |       150.478  |   39.6968  |