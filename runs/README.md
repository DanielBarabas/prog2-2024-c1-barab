# 2026-12-24

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     4.6821   |       0        |   0.222585 |
| barab-szabi-2        |     6.34808  |       0.313369 |   0.290878 |
| barab-szabi-1        |     0.277211 |       0.28303  |   0.302771 |
| k-d_tree_pandas      |     0.279083 |       0.248732 |   0.348651 |
| k-d_tree_polars      |     0.294744 |       0.407681 |   0.375281 |
| Bori_Aron_solution-1 |     0.271284 |       0.354177 |   0.384029 |
| k-d_tree_sklearn     |     1.80098  |       0.694282 |   0.67713  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.265841 |       0.27911  |   0.290635 |
| k-d_tree_polars      |     0.306206 |       0.335491 |   0.315728 |
| barab-szabi-2        |     0.288846 |       0.34303  |   0.326184 |
| k-d_tree_pandas      |     0.269114 |       0.245414 |   0.351607 |
| Bori_Aron_solution-1 |     0.262129 |       0.35642  |   0.389739 |
| k-d_tree_sklearn     |     0.29112  |       0.647365 |   0.690547 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.264818 |       0.295446 |   0.298602 |
| barab-szabi-2        |     0.283856 |       0.306797 |   0.302118 |
| k-d_tree_polars      |     0.26614  |       0.292978 |   0.302665 |
| Bori_Aron_solution-1 |     0.262539 |       0.374772 |   0.343446 |
| k-d_tree_pandas      |     0.266323 |       0.24935  |   0.365262 |
| k-d_tree_sklearn     |     0.275298 |       0.691849 |   0.685095 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.266322 |       0.33777  |   0.300929 |
| barab-szabi-1        |     0.286112 |       0.356375 |   0.361202 |
| Bori_Aron_solution-1 |     0.268233 |       0.503361 |   0.393904 |
| k-d_tree_pandas      |     0.265975 |       0.354876 |   0.457228 |
| k-d_tree_polars      |     0.277877 |       0.383521 |   0.467852 |
| k-d_tree_sklearn     |     0.286943 |       0.822611 |   0.713031 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.274349 |       0.510915 |   0.334621 |
| Bori_Aron_solution-1 |     0.260487 |       0.887438 |   0.394415 |
| k-d_tree_polars      |     0.265334 |       0.573992 |   0.577127 |
| barab-szabi-1        |     0.265497 |       0.577156 |   0.606117 |
| k-d_tree_pandas      |     0.260834 |       0.458866 |   0.713094 |
| k-d_tree_sklearn     |     0.265839 |       1.3017   |   0.734799 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.262039 |        3.54135 |   0.600847 |
| Bori_Aron_solution-1 |     0.271232 |        6.68577 |   0.737475 |
| k-d_tree_sklearn     |     0.277507 |       12.0317  |   0.983313 |
| barab-szabi-1        |     0.263728 |        3.25569 |   4.46736  |
| k-d_tree_polars      |     0.269799 |        3.20186 |   4.5404   |
| k-d_tree_pandas      |     0.294825 |        2.14062 |   4.79671  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.287757 |       155.162  |    2.22803 |
| barab-szabi-2        |     0.275409 |        61.1721 |    3.04898 |
| Bori_Aron_solution-1 |     0.266175 |       113.948  |   21.8413  |