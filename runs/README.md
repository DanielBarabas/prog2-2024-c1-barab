# 2026-12-16

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     6.3622   |       1e-06    |   0.342823 |
| barab-szabi-2        |     0.420508 |       0.415062 |   0.413075 |
| barab-szabi-1        |     0.41684  |       0.408651 |   0.424622 |
| k-d_tree_polars      |     0.419266 |       0.42152  |   0.432052 |
| Bori_Aron_solution-1 |     4.16915  |       0.527731 |   0.482007 |
| k-d_tree_pandas      |     0.416165 |       0.379133 |   0.527883 |
| k-d_tree_sklearn     |     8.46921  |       0.995886 |   1.0557   |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.421703 |       0.425502 |   0.4129   |
| k-d_tree_polars      |     0.41941  |       0.413681 |   0.440471 |
| barab-szabi-1        |     0.419587 |       0.426972 |   0.442852 |
| Bori_Aron_solution-1 |     0.417672 |       0.53271  |   0.53443  |
| k-d_tree_pandas      |     0.418783 |       0.396438 |   0.546588 |
| k-d_tree_sklearn     |     0.423946 |       0.962794 |   1.10049  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.418288 |       0.443008 |   0.428812 |
| k-d_tree_polars      |     0.421654 |       0.445221 |   0.458095 |
| Bori_Aron_solution-1 |     0.415255 |       0.574057 |   0.556328 |
| k-d_tree_pandas      |     0.422539 |       0.404269 |   0.578987 |
| barab-szabi-1        |     0.42447  |       0.462543 |   0.620598 |
| k-d_tree_sklearn     |     0.428493 |       1.07062  |   1.06174  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.420643 |       0.498977 |   0.457583 |
| k-d_tree_polars      |     0.42313  |       0.56301  |   0.53352  |
| barab-szabi-1        |     0.412725 |       0.563676 |   0.544361 |
| Bori_Aron_solution-1 |     0.417379 |       0.744222 |   0.552963 |
| k-d_tree_pandas      |     0.431076 |       0.477288 |   0.689469 |
| k-d_tree_sklearn     |     0.438175 |       1.25574  |   1.09748  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.419111 |       0.748451 |   0.529945 |
| Bori_Aron_solution-1 |     0.416527 |       1.353    |   0.599383 |
| k-d_tree_polars      |     0.411913 |       0.873731 |   0.864408 |
| barab-szabi-1        |     0.414503 |       0.882761 |   0.91151  |
| k-d_tree_pandas      |     0.41451  |       0.729816 |   1.0646   |
| k-d_tree_sklearn     |     0.422366 |       2.05695  |   1.17697  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.410937 |        4.61444 |   0.756479 |
| Bori_Aron_solution-1 |     0.414716 |        9.74722 |   1.03818  |
| k-d_tree_sklearn     |     0.414145 |       15.0213  |   1.25556  |
| barab-szabi-1        |     0.432268 |        5.3548  |   6.30089  |
| k-d_tree_polars      |     0.430679 |        5.21416 |   6.34299  |
| k-d_tree_pandas      |     0.414166 |        3.79897 |   6.94289  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.549132 |        66.3509 |    3.62407 |
| k-d_tree_sklearn     |     0.650495 |       187.782  |    4.32457 |
| Bori_Aron_solution-1 |     0.421663 |       158.178  |   40.9543  |