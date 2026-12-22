# 2026-12-22

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     5.12778  |       0        |   0.243143 |
| barab-szabi-2        |     7.51669  |       0.319216 |   0.272924 |
| barab-szabi-1        |     0.282465 |       0.303551 |   0.297477 |
| k-d_tree_polars      |     0.293845 |       0.264207 |   0.304153 |
| k-d_tree_pandas      |     0.287691 |       0.260512 |   0.359726 |
| Bori_Aron_solution-1 |     0.282527 |       0.367575 |   0.368868 |
| k-d_tree_sklearn     |     2.0177   |       0.707526 |   0.708725 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.281903 |       0.28885  |   0.292114 |
| barab-szabi-2        |     0.28571  |       0.300779 |   0.292802 |
| k-d_tree_polars      |     0.27565  |       0.287405 |   0.296852 |
| Bori_Aron_solution-1 |     0.275069 |       0.362944 |   0.35702  |
| k-d_tree_pandas      |     0.281778 |       0.250432 |   0.363047 |
| k-d_tree_sklearn     |     0.283061 |       0.675155 |   0.69587  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.282651 |       0.316212 |   0.290582 |
| barab-szabi-1        |     0.280625 |       0.309921 |   0.311033 |
| k-d_tree_polars      |     0.279589 |       0.298285 |   0.313798 |
| Bori_Aron_solution-1 |     0.275209 |       0.389131 |   0.356146 |
| k-d_tree_pandas      |     0.280338 |       0.261869 |   0.386342 |
| k-d_tree_sklearn     |     0.28271  |       0.698489 |   0.781146 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.282953 |       0.365792 |   0.325103 |
| Bori_Aron_solution-1 |     0.279838 |       0.509175 |   0.372905 |
| k-d_tree_polars      |     0.284451 |       0.37781  |   0.374402 |
| barab-szabi-1        |     0.278039 |       0.378992 |   0.38801  |
| k-d_tree_pandas      |     0.281851 |       0.316923 |   0.46655  |
| k-d_tree_sklearn     |     0.311488 |       0.853784 |   0.734199 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.283815 |       0.528217 |   0.35394  |
| Bori_Aron_solution-1 |     0.282173 |       0.93186  |   0.413062 |
| k-d_tree_polars      |     0.284241 |       0.568812 |   0.618577 |
| barab-szabi-1        |     0.282865 |       0.567284 |   0.649215 |
| k-d_tree_pandas      |     0.283993 |       0.483076 |   0.738732 |
| k-d_tree_sklearn     |     0.279636 |       1.34782  |   0.768399 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.290225 |        3.79623 |   0.633021 |
| Bori_Aron_solution-1 |     0.283302 |        7.18229 |   0.777765 |
| k-d_tree_sklearn     |     0.287803 |       12.0275  |   0.864848 |
| k-d_tree_polars      |     0.285782 |        3.34462 |   4.75956  |
| barab-szabi-1        |     0.281489 |        3.38712 |   4.88513  |
| k-d_tree_pandas      |     0.279459 |        2.28264 |   5.13631  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |      0.29416 |       155.952  |    2.22352 |
| barab-szabi-2        |      0.28247 |        59.4528 |    3.16806 |
| Bori_Aron_solution-1 |      0.26688 |       118.765  |   20.4345  |