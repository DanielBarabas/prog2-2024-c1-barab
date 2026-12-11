# 2026-12-11

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.05261  |       1e-06    |   0.341229 |
| barab-szabi-1        |     0.4164   |       0.412972 |   0.429765 |
| barab-szabi-2        |     0.447517 |       0.413476 |   0.431965 |
| k-d_tree_polars      |     0.426208 |       0.401259 |   0.434125 |
| Bori_Aron_solution-1 |     4.32743  |       0.500955 |   0.464837 |
| k-d_tree_pandas      |     0.429316 |       0.384041 |   0.534596 |
| k-d_tree_sklearn     |     7.31099  |       0.95405  |   1.04286  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.412195 |       0.412646 |   0.407393 |
| barab-szabi-1        |     0.412812 |       0.404191 |   0.428845 |
| k-d_tree_polars      |     0.4116   |       0.40696  |   0.43057  |
| Bori_Aron_solution-1 |     0.408662 |       0.524992 |   0.519525 |
| k-d_tree_pandas      |     0.41519  |       0.378035 |   0.526336 |
| k-d_tree_sklearn     |     0.416071 |       0.934762 |   1.00787  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.410502 |       0.436136 |   0.40878  |
| k-d_tree_polars      |     0.416749 |       0.446027 |   0.449301 |
| barab-szabi-1        |     0.415144 |       0.440862 |   0.453632 |
| Bori_Aron_solution-1 |     0.425455 |       0.57078  |   0.520856 |
| k-d_tree_pandas      |     0.418417 |       0.392082 |   0.628801 |
| k-d_tree_sklearn     |     0.419319 |       0.984483 |   1.01981  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.413921 |       0.49656  |   0.449637 |
| k-d_tree_polars      |     0.418947 |       0.573652 |   0.536409 |
| barab-szabi-1        |     0.415931 |       0.562152 |   0.540175 |
| Bori_Aron_solution-1 |     0.419312 |       0.73693  |   0.578881 |
| k-d_tree_pandas      |     0.415805 |       0.479436 |   0.680385 |
| k-d_tree_sklearn     |     0.431671 |       1.21508  |   1.04961  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.417226 |       0.726713 |   0.510473 |
| Bori_Aron_solution-1 |     0.40629  |       1.35037  |   0.596104 |
| k-d_tree_polars      |     0.414862 |       0.930908 |   0.862854 |
| barab-szabi-1        |     0.421584 |       0.947359 |   0.908463 |
| k-d_tree_pandas      |     0.411388 |       0.736649 |   1.06343  |
| k-d_tree_sklearn     |     0.419396 |       2.09813  |   1.13567  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.413395 |        4.65429 |   0.744652 |
| Bori_Aron_solution-1 |     0.411615 |        9.81749 |   1.05271  |
| k-d_tree_sklearn     |     0.423865 |       15.0187  |   1.24691  |
| barab-szabi-1        |     0.418086 |        5.25365 |   6.0669   |
| k-d_tree_polars      |     0.409629 |        5.20274 |   6.06769  |
| k-d_tree_pandas      |     0.413797 |        3.7681  |   6.38719  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.530702 |        63.5004 |    3.53046 |
| k-d_tree_sklearn     |     0.748431 |       183.185  |    4.26562 |
| Bori_Aron_solution-1 |     0.407955 |       154.208  |   38.9726  |