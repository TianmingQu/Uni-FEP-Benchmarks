# Class B - neutral, growth or aromatic ring involved

Mutations in this class are run with **24 lambda windows**. A larger dummy region must be grown or removed, and ring systems add bonded and torsional terms along the path.

The measured thermodynamic length of the alchemical path, D = sum of -ln(p_accept) over adjacent
window pairs, has a median of **13.6** for this class (class A 12.4, class B 13.6, class C 29.6).
See [../docs/protocol.md](../docs/protocol.md) for the full rationale and the empirical
validation of the split.

## Results

N: 11 included (10 excluded)
RMSE: 0.80 kcal/mol
R2: 0.60
MUE: 0.62
Kendall tau: 0.26
Bias: +0.07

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
| 3H2K | 7.5 |         5 |        1 |
| 2PDG | 8.0 |         3 |        2 |
| 2FGU | 5.0 |         2 |        2 |
| 2IKI | 8.0 |         2 |        1 |
| 2PZN | 8.0 |         2 |        1 |
| 1A4H | 7.4 |         1 |        1 |
| 1AMW | 7.4 |         1 |        1 |
| 2PDJ | 8.0 |         1 |        1 |
| 2WDS | 8.0 |         1 |        1 |
| 3LD5 | 8.0 |         1 |        0 |
| 3LQG | 8.0 |         1 |        0 |
| 3LQL | 8.0 |         1 |        0 |

## Protocols used

| Protocol       | Systems |
| -------------- | ------: |
| baseline       |      10 |
| pocket-heating |       1 |
