# 2026-12-08

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     7.4135   |       1e-06    |   0.350481 |
| barab-szabi-2        |     0.445292 |       0.417387 |   0.414265 |
| k-d_tree_polars      |     0.447183 |       0.426492 |   0.428982 |
| barab-szabi-1        |     0.442176 |       0.420329 |   0.441556 |
| Bori_Aron_solution-1 |     4.29425  |       0.517557 |   0.47507  |
| k-d_tree_pandas      |     0.444113 |       0.382374 |   0.543104 |
| k-d_tree_sklearn     |     6.36169  |       1.00545  |   1.04245  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.448797 |       0.442818 |   0.42064  |
| barab-szabi-1        |     0.445372 |       0.426608 |   0.431819 |
| k-d_tree_polars      |     0.448858 |       0.419431 |   0.436763 |
| Bori_Aron_solution-1 |     0.438643 |       0.540632 |   0.531354 |
| k-d_tree_pandas      |     0.448696 |       0.388688 |   0.541543 |
| k-d_tree_sklearn     |     0.449008 |       0.981226 |   1.04801  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.463786 |       0.441128 |   0.455978 |
| k-d_tree_polars      |     0.446704 |       0.443708 |   0.464602 |
| barab-szabi-1        |     0.456643 |       0.482183 |   0.488676 |
| Bori_Aron_solution-1 |     0.441188 |       0.593351 |   0.531369 |
| k-d_tree_pandas      |     0.448071 |       0.407444 |   0.579438 |
| k-d_tree_sklearn     |     0.449343 |       1.02224  |   1.05615  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.455015 |       0.527974 |   0.47432  |
| k-d_tree_polars      |     0.456928 |       0.579692 |   0.557418 |
| Bori_Aron_solution-1 |     0.480433 |       0.843518 |   0.56619  |
| barab-szabi-1        |     0.449416 |       0.602755 |   0.584186 |
| k-d_tree_pandas      |     0.453964 |       0.503925 |   0.713187 |
| k-d_tree_sklearn     |     0.462547 |       1.30251  |   1.14416  |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.450738 |       0.811322 |   0.556845 |
| Bori_Aron_solution-1 |     0.448218 |       1.5012   |   0.615982 |
| k-d_tree_polars      |     0.455018 |       0.885899 |   0.978168 |
| barab-szabi-1        |     0.447615 |       0.894433 |   1.01584  |
| k-d_tree_sklearn     |     0.45819  |       2.15047  |   1.19478  |
| k-d_tree_pandas      |     0.460864 |       0.783304 |   1.21152  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.444995 |        5.61427 |    0.84326 |
| Bori_Aron_solution-1 |     0.443265 |       11.386   |    1.10966 |
| k-d_tree_sklearn     |     0.451441 |       16.2599  |    1.28706 |
| k-d_tree_polars      |     0.446036 |        5.00135 |    7.38985 |
| barab-szabi-1        |     0.446357 |        4.96045 |    7.4093  |
| k-d_tree_pandas      |     0.44798  |        4.03306 |    7.71716 |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.587138 |       259.76   |    3.95136 |
| barab-szabi-2        |     0.553642 |        79.3999 |    4.13879 |
| Bori_Aron_solution-1 |     0.439322 |       159.46   |   22.0901  |