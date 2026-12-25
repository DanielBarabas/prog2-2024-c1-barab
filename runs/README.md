# 2026-12-25

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     8.89275  |       0.448727 |   0.403699 |
| solution-1           |     7.50925  |       1e-06    |   0.416532 |
| k-d_tree_polars      |     0.411148 |       0.408221 |   0.425999 |
| barab-szabi-1        |     0.416067 |       0.398175 |   0.436798 |
| Bori_Aron_solution-1 |     0.410897 |       0.515407 |   0.517976 |
| k-d_tree_pandas      |     0.414649 |       0.373572 |   0.519626 |
| k-d_tree_sklearn     |     2.52763  |       0.951191 |   0.993163 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.412043 |       0.410997 |   0.404594 |
| k-d_tree_polars      |     0.417512 |       0.444631 |   0.43027  |
| barab-szabi-1        |     0.417655 |       0.406856 |   0.430688 |
| k-d_tree_pandas      |     0.410319 |       0.379655 |   0.530227 |
| Bori_Aron_solution-1 |     0.413281 |       0.532373 |   0.55351  |
| k-d_tree_sklearn     |     0.414818 |       0.93481  |   0.997755 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.416139 |       0.437653 |   0.412805 |
| barab-szabi-1        |     0.4217   |       0.431635 |   0.447364 |
| k-d_tree_polars      |     0.412754 |       0.467144 |   0.52329  |
| Bori_Aron_solution-1 |     0.408447 |       0.563287 |   0.525016 |
| k-d_tree_pandas      |     0.411471 |       0.394266 |   0.562807 |
| k-d_tree_sklearn     |     0.418015 |       0.978359 |   1.01706  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_polars      |     0.41401  |       0.569664 |   0.531656 |
| barab-szabi-1        |     0.413021 |       0.558729 |   0.536704 |
| Bori_Aron_solution-1 |     0.405261 |       0.730196 |   0.540074 |
| k-d_tree_pandas      |     0.414092 |       0.478781 |   0.676354 |
| barab-szabi-2        |     0.417353 |       0.619255 |   0.794267 |
| k-d_tree_sklearn     |     0.455344 |       1.22948  |   1.05082  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.411521 |       0.737791 |   0.507201 |
| Bori_Aron_solution-1 |     0.405769 |       1.35003  |   0.585676 |
| k-d_tree_polars      |     0.413158 |       0.921005 |   0.872689 |
| barab-szabi-1        |     0.410207 |       0.906674 |   0.908739 |
| k-d_tree_pandas      |     0.414272 |       0.733823 |   1.08023  |
| k-d_tree_sklearn     |     0.416147 |       2.07325  |   1.12214  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.411587 |        4.55094 |   0.742431 |
| Bori_Aron_solution-1 |     0.404607 |        9.78949 |   1.04652  |
| k-d_tree_sklearn     |     0.415889 |       14.7909  |   1.27012  |
| k-d_tree_polars      |     0.409709 |        5.23952 |   6.03984  |
| barab-szabi-1        |     0.416651 |        5.4584  |   6.04893  |
| k-d_tree_pandas      |     0.409707 |        3.79452 |   6.34682  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.410605 |        66.4844 |    3.43589 |
| k-d_tree_sklearn     |     0.423183 |       181.893  |    3.88488 |
| Bori_Aron_solution-1 |     0.417072 |       151.824  |   38.1198  |