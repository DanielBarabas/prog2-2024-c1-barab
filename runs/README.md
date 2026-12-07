# 2026-12-07

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     5.4276   |       1e-06    |   0.282826 |
| k-d_tree_polars      |     0.339132 |       0.325812 |   0.342773 |
| barab-szabi-1        |     0.335909 |       0.321341 |   0.346471 |
| Bori_Aron_solution-1 |     3.38637  |       0.403471 |   0.376213 |
| barab-szabi-2        |     0.336669 |       0.329328 |   0.376403 |
| k-d_tree_pandas      |     0.338855 |       0.309592 |   0.42125  |
| k-d_tree_sklearn     |     6.59449  |       0.782727 |   0.827005 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.349481 |       0.35392  |   0.334293 |
| barab-szabi-1        |     0.339132 |       0.364076 |   0.371794 |
| Bori_Aron_solution-1 |     0.328968 |       0.427088 |   0.422587 |
| k-d_tree_pandas      |     0.342643 |       0.321286 |   0.436946 |
| k-d_tree_polars      |     0.353518 |       0.351368 |   0.454673 |
| k-d_tree_sklearn     |     0.341475 |       0.793576 |   0.843654 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.342257 |       0.357502 |   0.34522  |
| k-d_tree_polars      |     0.338081 |       0.365409 |   0.374829 |
| barab-szabi-1        |     0.339071 |       0.358304 |   0.377148 |
| Bori_Aron_solution-1 |     0.333725 |       0.469758 |   0.421757 |
| k-d_tree_pandas      |     0.33615  |       0.327299 |   0.46026  |
| k-d_tree_sklearn     |     0.34085  |       0.807599 |   0.840596 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.340403 |       0.441669 |   0.380139 |
| Bori_Aron_solution-1 |     0.331331 |       0.61434  |   0.445456 |
| k-d_tree_polars      |     0.334521 |       0.474687 |   0.447443 |
| barab-szabi-1        |     0.33701  |       0.470937 |   0.450512 |
| k-d_tree_pandas      |     0.342371 |       0.400672 |   0.563457 |
| k-d_tree_sklearn     |     0.341127 |       1.01037  |   0.862807 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.340243 |       0.633551 |   0.434701 |
| Bori_Aron_solution-1 |     0.335019 |       1.12514  |   0.494783 |
| k-d_tree_polars      |     0.339662 |       0.781395 |   0.72608  |
| barab-szabi-1        |     0.340112 |       0.784105 |   0.755934 |
| k-d_tree_pandas      |     0.338516 |       0.619534 |   0.894294 |
| k-d_tree_sklearn     |     0.342569 |       1.95338  |   0.922714 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.33936  |        3.66113 |   0.660153 |
| Bori_Aron_solution-1 |     0.334409 |        8.1543  |   0.904709 |
| k-d_tree_sklearn     |     0.344147 |       11.7598  |   1.06453  |
| k-d_tree_polars      |     0.338138 |        4.87998 |   4.78394  |
| barab-szabi-1        |     0.342823 |        4.67077 |   4.83357  |
| k-d_tree_pandas      |     0.341207 |        3.20328 |   5.05477  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.432729 |        53.8436 |    3.21854 |
| k-d_tree_sklearn     |     0.666642 |       151.585  |    3.65062 |
| Bori_Aron_solution-1 |     0.337013 |       129.293  |   24.1858  |