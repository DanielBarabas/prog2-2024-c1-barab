# 2026-12-18

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.13474  |       1e-06    |   0.393486 |
| barab-szabi-2        |     9.13497  |       0.470037 |   0.42228  |
| k-d_tree_polars      |     0.423798 |       0.407801 |   0.43859  |
| barab-szabi-1        |     0.427414 |       0.416098 |   0.453217 |
| Bori_Aron_solution-1 |     0.418291 |       0.536196 |   0.537917 |
| k-d_tree_pandas      |     0.423431 |       0.381839 |   0.539216 |
| k-d_tree_sklearn     |     2.61556  |       1.00856  |   1.06594  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.424176 |       0.41414  |   0.438514 |
| k-d_tree_polars      |     0.42985  |       0.434593 |   0.44739  |
| barab-szabi-2        |     0.431952 |       0.42365  |   0.455688 |
| k-d_tree_pandas      |     0.423406 |       0.388799 |   0.545161 |
| Bori_Aron_solution-1 |     0.431304 |       0.545542 |   0.562855 |
| k-d_tree_sklearn     |     0.423794 |       0.984356 |   1.05722  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.416594 |       0.436065 |   0.424473 |
| k-d_tree_polars      |     0.427125 |       0.443007 |   0.466749 |
| barab-szabi-1        |     0.434027 |       0.456831 |   0.474318 |
| Bori_Aron_solution-1 |     0.416286 |       0.575097 |   0.539593 |
| k-d_tree_pandas      |     0.420879 |       0.403097 |   0.602129 |
| k-d_tree_sklearn     |     0.429963 |       1.0035   |   1.06949  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_polars      |     0.424243 |       0.561094 |   0.541094 |
| barab-szabi-1        |     0.427918 |       0.574076 |   0.545145 |
| Bori_Aron_solution-1 |     0.416782 |       0.749822 |   0.553903 |
| barab-szabi-2        |     0.425888 |       0.523196 |   0.627419 |
| k-d_tree_pandas      |     0.420108 |       0.485878 |   0.695753 |
| k-d_tree_sklearn     |     0.432183 |       1.2395   |   1.09438  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.419308 |       0.738766 |   0.52804  |
| Bori_Aron_solution-1 |     0.418184 |       1.36865  |   0.59377  |
| k-d_tree_polars      |     0.417679 |       0.925323 |   0.895217 |
| barab-szabi-1        |     0.417949 |       0.950646 |   0.927792 |
| k-d_tree_pandas      |     0.420699 |       0.753565 |   1.09734  |
| k-d_tree_sklearn     |     0.425113 |       2.13463  |   1.14504  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.425923 |        5.14813 |   0.882064 |
| Bori_Aron_solution-1 |     0.418802 |       10.2265  |   1.08061  |
| k-d_tree_sklearn     |     0.427656 |       15.6241  |   1.36464  |
| k-d_tree_polars      |     0.426211 |        5.26494 |   6.43271  |
| barab-szabi-1        |     0.426194 |        5.46385 |   6.51588  |
| k-d_tree_pandas      |     0.431131 |        3.81227 |   6.85344  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.42329  |        68.0947 |    3.47872 |
| k-d_tree_sklearn     |     0.434867 |       187.235  |    3.87142 |
| Bori_Aron_solution-1 |     0.412068 |       152.156  |   41.2036  |