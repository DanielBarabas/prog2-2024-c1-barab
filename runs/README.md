# 2026-12-10

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     4.80915  |       1e-06    |   0.210141 |
| barab-szabi-2        |     0.265436 |       0.275676 |   0.268855 |
| barab-szabi-1        |     0.271523 |       0.271365 |   0.271914 |
| k-d_tree_polars      |     0.270552 |       0.276298 |   0.280903 |
| Bori_Aron_solution-1 |     2.8954   |       0.317861 |   0.291919 |
| k-d_tree_pandas      |     0.264161 |       0.2361   |   0.354746 |
| k-d_tree_sklearn     |     5.06703  |       0.653545 |   0.669978 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.26545  |       0.277562 |   0.280205 |
| k-d_tree_polars      |     0.268637 |       0.280958 |   0.282885 |
| barab-szabi-1        |     0.268128 |       0.273893 |   0.283512 |
| Bori_Aron_solution-1 |     0.263109 |       0.339851 |   0.338127 |
| k-d_tree_pandas      |     0.264617 |       0.240404 |   0.345778 |
| k-d_tree_sklearn     |     0.269021 |       0.638948 |   0.6716   |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_polars      |     0.283453 |       0.299903 |   0.299325 |
| barab-szabi-2        |     0.266456 |       0.331863 |   0.300225 |
| barab-szabi-1        |     0.277441 |       0.298352 |   0.305724 |
| Bori_Aron_solution-1 |     0.264817 |       0.422848 |   0.362135 |
| k-d_tree_pandas      |     0.268971 |       0.246524 |   0.362342 |
| k-d_tree_sklearn     |     0.276459 |       0.71697  |   0.692843 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.291059 |       0.349404 |   0.304824 |
| barab-szabi-1        |     0.287987 |       0.357944 |   0.3634   |
| Bori_Aron_solution-1 |     0.274356 |       0.49679  |   0.367613 |
| k-d_tree_polars      |     0.291095 |       0.387744 |   0.375576 |
| k-d_tree_pandas      |     0.288512 |       0.316235 |   0.466133 |
| k-d_tree_sklearn     |     0.306041 |       0.848813 |   0.743835 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.27271  |       0.523887 |   0.375715 |
| Bori_Aron_solution-1 |     0.264971 |       0.906278 |   0.455399 |
| k-d_tree_polars      |     0.309581 |       0.573041 |   0.606098 |
| barab-szabi-1        |     0.283597 |       0.594178 |   0.6375   |
| k-d_tree_pandas      |     0.271136 |       0.486406 |   0.757311 |
| k-d_tree_sklearn     |     0.286085 |       1.3707   |   0.764539 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.325365 |        3.94456 |   0.689611 |
| Bori_Aron_solution-1 |     0.275938 |        6.59207 |   0.734878 |
| k-d_tree_sklearn     |     0.280009 |       12.6662  |   1.12109  |
| k-d_tree_polars      |     0.339046 |        3.42963 |   5.05171  |
| barab-szabi-1        |     0.335473 |        3.34276 |   5.15125  |
| k-d_tree_pandas      |     0.346089 |        2.34418 |   5.47675  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.511401 |       162.219  |    2.48331 |
| barab-szabi-2        |     0.346908 |        56.1557 |    3.1462  |
| Bori_Aron_solution-1 |     0.326611 |       120      |   22.5371  |