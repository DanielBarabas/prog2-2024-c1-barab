# 2026-12-30

## Inputs: 1000, Queries 20

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| solution-1           |     6.28253  |       1e-06    |   0.328572 |
| barab-szabi-2        |     8.46184  |       0.436558 |   0.391436 |
| barab-szabi-1        |     0.403281 |       0.402932 |   0.41239  |
| k-d_tree_polars      |     0.401616 |       0.385189 |   0.412616 |
| Bori_Aron_solution-1 |     0.401044 |       0.506631 |   0.501405 |
| k-d_tree_pandas      |     0.407296 |       0.365016 |   0.51379  |
| k-d_tree_sklearn     |     2.41561  |       0.928029 |   0.97468  |

## Inputs: 10000, Queries 50

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.399649 |       0.410365 |   0.40472  |
| k-d_tree_polars      |     0.410664 |       0.402372 |   0.416368 |
| barab-szabi-1        |     0.407017 |       0.406442 |   0.422035 |
| Bori_Aron_solution-1 |     0.405787 |       0.522105 |   0.51796  |
| k-d_tree_pandas      |     0.411348 |       0.375642 |   0.524408 |
| k-d_tree_sklearn     |     0.412241 |       0.937875 |   1.00353  |

## Inputs: 50000, Queries 200

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.410066 |       0.416927 |   0.400535 |
| barab-szabi-1        |     0.409001 |       0.441622 |   0.45085  |
| k-d_tree_polars      |     0.407748 |       0.433825 |   0.454976 |
| Bori_Aron_solution-1 |     0.405039 |       0.563292 |   0.518565 |
| k-d_tree_pandas      |     0.407578 |       0.391157 |   0.555028 |
| k-d_tree_sklearn     |     0.40932  |       1.00283  |   1.00499  |

## Inputs: 250000, Queries 500

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.405058 |       0.548775 |   0.481024 |
| k-d_tree_polars      |     0.399508 |       0.538246 |   0.512937 |
| Bori_Aron_solution-1 |     0.396758 |       0.712359 |   0.523467 |
| barab-szabi-1        |     0.403873 |       0.552937 |   0.525097 |
| k-d_tree_pandas      |     0.400256 |       0.462644 |   0.653827 |
| k-d_tree_sklearn     |     0.408609 |       1.16787  |   1.023    |

## Inputs: 1000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.398956 |       0.712535 |   0.496867 |
| Bori_Aron_solution-1 |     0.388651 |       1.29275  |   0.565057 |
| k-d_tree_polars      |     0.397557 |       0.835248 |   0.832914 |
| barab-szabi-1        |     0.398152 |       0.839557 |   0.872015 |
| k-d_tree_pandas      |     0.40421  |       0.712073 |   1.04125  |
| k-d_tree_sklearn     |     0.400822 |       1.9459   |   1.07303  |

## Inputs: 10000000, Queries 1000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.399781 |        4.46268 |   0.728413 |
| Bori_Aron_solution-1 |     0.41185  |        9.52684 |   1.02668  |
| k-d_tree_sklearn     |     0.404933 |       14.2605  |   1.21897  |
| k-d_tree_polars      |     0.399913 |        5.03435 |   5.70156  |
| barab-szabi-1        |     0.398521 |        5.13229 |   5.98168  |
| k-d_tree_pandas      |     0.399786 |        3.65719 |   6.15904  |

## Inputs: 100000000, Queries 10000

| solution             |   setup_time |   preproc_time |   run_time |
|:---------------------|-------------:|---------------:|-----------:|
| barab-szabi-2        |     0.390251 |        64.8975 |    3.34222 |
| k-d_tree_sklearn     |     0.404346 |       172.784  |    3.70708 |
| Bori_Aron_solution-1 |     0.383404 |       151.014  |   42.0554  |