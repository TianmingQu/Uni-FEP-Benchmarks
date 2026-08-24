# Covalent FEP Benchmark - Uni-FEP-Benchmarks layout

Reversible-covalent RBFE benchmarks for Uni-FEP, packaged to drop straight into
[Uni-FEP-Benchmarks](https://github.com/dptech-corp/Uni-FEP-Benchmarks).

**5 systems, 47 ligands, 41 edges.** All campaigns: AM1-BCC (GAFF2), 5 ns/leg.

| Directory | Target | Warhead | Cys | Edges | n | Pearson R | RMSE |
|---|---|---|---|--:|--:|--:|--:|
| `Covalent\|hCatL\|Bonatto2021` | hCatL | nitrile | CYS25 | 6 | 8 | 0.685 | 0.859 |
| `Covalent\|hCatL\|Lameira2019` | hCatL | nitrile | CYS25 | 4 | 5 | 0.901 | 0.397 |
| `Covalent\|hCatL\|Hardegger2011` | hCatL | nitrile | CYS25 | 6 | 7 | -0.592 | 1.433 |
| `Covalent\|CAPN1\|Chatterjee1996` | CAPN1 | alpha-ketoamide | CYS115 | 6 | 7 | 0.131 | 0.700 |
| `Covalent\|CRUZAIN\|Avelar2015` | CRUZAIN | nitrile | CYS25 | 19 | 20 | 0.654 | 0.856 |

## Layout

Each system directory follows the upstream `<SOURCE>|<TARGET>|<SERIES_ID>` convention and
carries the four upstream files verbatim, so existing tooling reads it unchanged:

```
uni_fep_benchmarks/Covalent|hCatL|Bonatto2021/
|-- protein.pdb        # upstream: gap-filled receptor actually simulated
|-- ref_ligand.sdf     # upstream: covalent ADDUCT of the reference ligand
|-- result_dG.csv      # upstream: ligand_smiles, ligand_name, exp_dG, fep_dG, fep_dG_std
|-- result_dG.png      # upstream: predicted vs experimental
|-- covalent.json      # EXTENSION: warhead, attachment residue, protocol, dG convention
|-- edges.csv          # EXTENSION: per-edge ddG + BAR error (the primary RBFE data)
`-- poses/             # EXTENSION: pose_*.sdf (adducts), ligand_*.sdf (free), *_crystal.pdb
```

### Why the extensions are needed

The upstream four-file schema describes a **non-covalent** system: one receptor, one
reference ligand, and a per-ligand dG table. Three facts about a covalent benchmark have
nowhere to live in it, and dropping them would make these systems irreproducible:

1. **Which residue the ligand is bonded to.** Determined here geometrically (closest CYS
   `SG` to the adduct sulfur) and recorded in `covalent.json`; independently consistent
   with the literature for all five systems.
2. **The adduct geometry.** `ref_ligand.sdf` holds only the reference. Covalent FEP starts
   from the *bonded* pose, so every adduct is kept in `poses/pose_*.sdf` alongside the free
   ligand `poses/ligand_*.sdf` (adducts carry the extra capped-Cys atoms).
3. **That `fep_dG` is a shifted quantity.** These are RBFE runs: per-edge ddG is the measured
   observable. Per-ligand dG comes from an MLE over the edge network plus a single global
   mean-shift onto the experimental scale, so absolute values are not predictions.
   `edges.csv` preserves the unshifted primary data.

### `fep_dG_std` caveat

Propagated per-edge BAR statistical error through the MLE normal matrix (`pinv(A^T W A)`,
one gauge freedom). It is a **precision** estimate only and deliberately **excludes** the
global mean-shift uncertainty, so it is far smaller than upstream ChEMBL entries whose std
comes from a different estimator. Do not compare the two columns across covalent and
non-covalent directories.

## Merging upstream

```bash
cp -r uni_fep_benchmarks/Covalent* <Uni-FEP-Benchmarks>/uni_fep_benchmarks/
```

Directory names contain a literal `|`; quote paths in shell commands.

## Provenance

Regenerated from `covalent-fep-benchmark` v0.1.0 by `scripts/build_upstream_package.py`.
Per-series R / RMSE reproduce the source `metrics_vs_exp.csv` exactly. See `PROTOCOL.md`
for the simulation protocol and `CITATIONS.md` for the source publications.
