# Class C - charge-changing

Mutations in this class are run with **40 lambda windows**. Charge annihilation and creation dominate the path and require the finest discretisation.

The measured thermodynamic length of the alchemical path, D = sum of -ln(p_accept) over adjacent
window pairs, has a median of **29.6** for this class (class A 12.4, class B 13.6, class C 29.6).
See [../docs/protocol.md](../docs/protocol.md) for the full rationale and the empirical
validation of the split.

## Results

N: 37 included (2 excluded)
RMSE: 1.21 kcal/mol
R2: 0.60
MUE: 0.99
Kendall tau: 0.56
Bias: -0.00

<p align="center"><img src="result_ddG.png" width="440"></p>

## Contents

- `result_ddG.csv` - every mutation of this class, with a pointer to the entry it belongs to
- `result_ddG.png` - the plot above
- `stat.txt` - the numbers above

Structures are not duplicated here. The receptor and ligand for each mutation live in the entry
named in the `entry` column, under the top level of this directory.

## Complexes contributing to this class

| PDB  |  pH | Mutations | Included |
| ---- | --: | --------: | -------: |
| 2QEH | 7.4 |         5 |        4 |
| 1AMW | 7.4 |         4 |        4 |
| 2Q64 | 4.7 |         4 |        4 |
| 1A4H | 7.4 |         3 |        3 |
| 3AQT | 7.0 |         3 |        3 |
| 2II4 | 7.5 |         2 |        2 |
| 2JBZ | 8.0 |         2 |        2 |
| 2PQL | 7.4 |         2 |        2 |
| 3AFK | 7.4 |         2 |        2 |
| 3EEB | 7.4 |         2 |        2 |
| 3M3C | 7.4 |         2 |        2 |
| 3ZY2 | 7.5 |         2 |        2 |
| 1DF8 | 7.0 |         1 |        0 |
| 2PDP | 8.0 |         1 |        1 |
| 2PDQ | 8.0 |         1 |        1 |
| 2PDU | 8.0 |         1 |        1 |
| 2YGE | 7.4 |         1 |        1 |
| 3RDQ | 7.4 |         1 |        1 |

## Protocols used

| Protocol       | Systems |
| -------------- | ------: |
| baseline       |      31 |
| pocket-heating |       6 |
