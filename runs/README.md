# 2026-12-09

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.44422  |       1e-06    |   0.359659 |
| k-d_tree_polars      |     0.457897 |       0.432853 |   0.448775 |
| barab-szabi-1        |     0.463203 |       0.431231 |   0.456243 |
| barab-szabi-2        |     0.587339 |       0.489867 |   0.46643  |
| Bori_Aron_solution-1 |     4.2904   |       0.531261 |   0.490963 |
| k-d_tree_pandas      |     0.4589   |       0.38689  |   0.549171 |
| k-d_tree_sklearn     |     7.24728  |       1.04633  |   1.09518  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.461908 |       0.448355 |   0.43953  |
| barab-szabi-1        |     0.460489 |       0.441925 |   0.455019 |
| k-d_tree_polars      |     0.456284 |       0.437612 |   0.458496 |
| Bori_Aron_solution-1 |     0.452157 |       0.558494 |   0.546933 |
| k-d_tree_pandas      |     0.474593 |       0.403899 |   0.562199 |
| k-d_tree_sklearn     |     0.46293  |       1.03699  |   1.11715  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.451493 |       0.468402 |   0.456007 |
| k-d_tree_polars      |     0.455807 |       0.456553 |   0.474212 |
| barab-szabi-1        |     0.468584 |       0.451894 |   0.478423 |
| Bori_Aron_solution-1 |     0.454915 |       0.641699 |   0.555604 |
| k-d_tree_pandas      |     0.444968 |       0.406033 |   0.604958 |
| k-d_tree_sklearn     |     0.462656 |       1.07585  |   1.11194  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.458148 |       0.528919 |   0.477059 |
| Bori_Aron_solution-1 |     0.472512 |       0.786125 |   0.56778  |
| k-d_tree_polars      |     0.464621 |       0.596075 |   0.582322 |
| barab-szabi-1        |     0.462937 |       0.587953 |   0.5892   |
| k-d_tree_pandas      |     0.459731 |       0.509099 |   0.742439 |
| k-d_tree_sklearn     |     0.460216 |       1.30757  |   1.17563  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.451916 |       0.765725 |   0.524466 |
| Bori_Aron_solution-1 |     0.454106 |       1.50438  |   0.63667  |
| k-d_tree_polars      |     0.448853 |       0.942627 |   0.952796 |
| barab-szabi-1        |     0.446567 |       0.943264 |   1.00573  |
| k-d_tree_pandas      |     0.452206 |       0.805368 |   1.17136  |
| k-d_tree_sklearn     |     0.476365 |       2.11478  |   1.22846  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.445286 |        5.51807 |    0.89687 |
| Bori_Aron_solution-1 |     0.450792 |       11.478   |    1.13137 |
| k-d_tree_sklearn     |     0.458486 |       16.7177  |    1.35971 |
| k-d_tree_polars      |     0.444361 |        5.21443 |    6.85625 |
| barab-szabi-1        |     0.447686 |        5.28557 |    6.87649 |
| k-d_tree_pandas      |     0.443727 |        4.35303 |    7.2442  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.725565 |       236.203  |    4.4763  |
| barab-szabi-2        |     0.547367 |        75.0063 |    4.57589 |
| Bori_Aron_solution-1 |     0.445047 |       148.635  |   23.3266  |