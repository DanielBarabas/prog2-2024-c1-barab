# 2026-12-23

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     5.33297  |       1e-06    |   0.277254 |
| barab-szabi-2        |     7.45557  |       0.383256 |   0.33724  |
| k-d_tree_polars      |     0.35709  |       0.393113 |   0.355025 |
| barab-szabi-1        |     0.352656 |       0.366709 |   0.399983 |
| Bori_Aron_solution-1 |     0.356034 |       0.477956 |   0.461379 |
| k-d_tree_pandas      |     0.331393 |       0.381292 |   0.462176 |
| k-d_tree_sklearn     |     2.18659  |       0.828198 |   0.900854 |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-1        |     0.337723 |       0.362208 |   0.354863 |
| barab-szabi-2        |     0.338679 |       0.372639 |   0.355727 |
| k-d_tree_polars      |     0.338152 |       0.362306 |   0.362693 |
| k-d_tree_pandas      |     0.349565 |       0.324218 |   0.467548 |
| Bori_Aron_solution-1 |     0.339128 |       0.477449 |   0.495926 |
| k-d_tree_sklearn     |     0.360934 |       0.830079 |   0.937948 |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.355191 |       0.368146 |   0.35481  |
| barab-szabi-1        |     0.336418 |       0.376141 |   0.370988 |
| k-d_tree_polars      |     0.346416 |       0.375909 |   0.38025  |
| Bori_Aron_solution-1 |     0.341612 |       0.482632 |   0.45703  |
| k-d_tree_pandas      |     0.348038 |       0.329723 |   0.480618 |
| k-d_tree_sklearn     |     0.339728 |       0.862666 |   0.892863 |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.346778 |       0.406135 |   0.365772 |
| barab-szabi-1        |     0.347025 |       0.452217 |   0.420771 |
| k-d_tree_polars      |     0.33609  |       0.526628 |   0.451938 |
| Bori_Aron_solution-1 |     0.332726 |       0.608975 |   0.486789 |
| k-d_tree_pandas      |     0.343462 |       0.382241 |   0.547587 |
| k-d_tree_sklearn     |     0.333596 |       1.01016  |   0.934179 |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.315935 |       0.575648 |   0.407481 |
| Bori_Aron_solution-1 |     0.31943  |       1.03273  |   0.511331 |
| k-d_tree_polars      |     0.322273 |       0.662868 |   0.662894 |
| barab-szabi-1        |     0.289212 |       0.714388 |   0.712624 |
| k-d_tree_pandas      |     0.320494 |       0.475844 |   0.748732 |
| k-d_tree_sklearn     |     0.307133 |       1.58404  |   0.901012 |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.317023 |        4.11812 |   0.677639 |
| Bori_Aron_solution-1 |     0.269332 |        6.86122 |   0.755904 |
| k-d_tree_sklearn     |     0.346608 |       13.2117  |   0.94019  |
| k-d_tree_polars      |     0.281662 |        3.36567 |   4.74048  |
| barab-szabi-1        |     0.319936 |        3.51238 |   4.84954  |
| k-d_tree_pandas      |     0.296678 |        2.26035 |   5.50224  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| k-d_tree_sklearn     |     0.283008 |       170.468  |    2.4791  |
| barab-szabi-2        |     0.274629 |        59.2114 |    3.18534 |
| Bori_Aron_solution-1 |     0.335934 |       122.723  |   22.0931  |