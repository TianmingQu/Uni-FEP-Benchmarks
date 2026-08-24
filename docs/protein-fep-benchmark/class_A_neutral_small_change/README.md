# Class A - neutral, small change or truncation

Mutations in this class are run with **16 lambda windows**. Only side-chain van der Waals and torsional terms are perturbed, so the alchemical path is short.

The measured thermodynamic length of the alchemical path, D = sum of -ln(p_accept) over adjacent
window pairs, has a median of **12.4** for this class (class A 12.4, class B 13.6, class C 29.6).
See [../docs/protocol.md](../docs/protocol.md) for the full rationale and the empirical
validation of the split.

## Results

N: 39 included (2 excluded)
RMSE: 1.22 kcal/mol
R2: 0.42
MUE: 0.93
Kendall tau: 0.27
Bias: +0.15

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
| 1AMW | 7.4 |         6 |        6 |
| 1A4H | 7.4 |         5 |        5 |
| 3ZY2 | 7.5 |         5 |        5 |
| 1GZF | 7.4 |         2 |        2 |
| 1PWM | 8.0 |         2 |        2 |
| 2PQL | 7.4 |         2 |        2 |
| 2QEH | 7.4 |         2 |        2 |
| 2VWC | 7.4 |         2 |        2 |
| 3UJB | 7.5 |         2 |        2 |
| 1US0 | 8.0 |         1 |        1 |
| 1YON | 4.5 |         1 |        1 |
| 1YON | 7.7 |         1 |        1 |
| 2II4 | 7.5 |         1 |        1 |
| 2PD9 | 8.0 |         1 |        1 |
| 2PDG | 8.0 |         1 |        1 |
| 2YGF | 7.4 |         1 |        1 |
| 3EEB | 7.4 |         1 |        1 |
| 3H2K | 7.5 |         1 |        1 |
| 3LEP | 8.0 |         1 |        1 |
| 3LZ5 | 8.0 |         1 |        0 |
| 3M4H | 8.0 |         1 |        0 |
| 3UJ9 | 7.5 |         1 |        1 |

## Protocols used

| Protocol              | Systems |
| --------------------- | ------: |
| baseline              |      33 |
| baseline+lambda       |       1 |
| pocket-heating        |       3 |
| pocket-heating+lambda |       2 |
