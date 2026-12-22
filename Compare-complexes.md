```bash
icarus multimer 4hhb-assembly1.cif.gz 1hho-assembly1.cif.gz
```

`icarus multimer` finds which chain of one complex corresponds to which chain of the other, superposes the two complexes as a whole, and then looks for groups of subunits that moved against each other. These two files are haemoglobin without and with oxygen, as [biological assemblies](https://files.rcsb.org/download/4HHB-assembly1.cif.gz) from the PDB. The report says, among other things:

```
One rigid body (residue pairs in sequence order)
  chains paired   4 of 4 and 4 (10 residue pairs or more each); chain pairs aligned: A:A,B:B,C:A-2,D:B-2
  TM-score        0.9321 by complex 1, 0.9321 by complex 2

Rigid groups
  2 groups, each with its own superposition
  TM-score        0.9887 (one rigid body: 0.9321), both by the smaller complex
  group 1  287 residues · RMSD 0.95 A (286 of 287 within 5 A, core RMSD 0.90 A)
           A:A  B:B
  group 2  287 residues · RMSD 0.91 A (286 of 287 within 5 A, core RMSD 0.86 A)
           C:A-2  D:B-2
           against group 1          turned 13.0 deg, moved -1.6 A along the axis of the turn (its centre by 3.4 A)
```

This is the textbook movement of haemoglobin: each αβ pair stays rigid, and one turns by 13° against the other when oxygen binds.

A group can be several chains, one chain, or part of one. When chains are circular permutations of each other, the report adds the score with their pieces in any order.

## Files and options

The inputs are PDB or mmCIF files, also gzipped. Take the biological assembly from the PDB when you can, because the file of the crystal may hold half of the complex, or two copies of it. In old assembly files (`.pdb1`), the copies of a chain are separate models; add `--all-models` to read them all.

| Option | Effect |
|---|---|
| `--out-pdb moved.pdb` | write complex 1 on top of complex 2, each group with its own superposition |
| `--out-rigid-pdb rigid.pdb` | the same, as one rigid body |
| `--json motion.json` | everything, with the axis of each rotation and the paired residues |
| `--rigid` | skip the search for groups |
| `--tsv` | one line of numbers instead of the report |

For many pairs, list them in a file, two names per line:

```bash
icarus multimer --pairs pairs.tsv --dir assemblies/ --ext .cif.gz -o scores.tsv
```

## Search a database of complexes

```bash
icarus multimer query.cif assemblies/ -o hits.tsv
```

The second argument is a folder of complexes, or a database made from it, which is better for repeated searches:

```bash
icarus createdb --complexes assemblies/ complexes.icdb
icarus multimer query.cif complexes.icdb -o hits.tsv
icarus multimer query.cif complexes.icdb -o hits.tsv --groups
```

The hits come with the best TM-score first (`tm1`, divided by the size of the query). A hit has a TM-score of at least 0.5 by the smaller complex and shares at least two chains with the query. Change this with `--min-tm` and `--min-chains`. With `--groups`, ICARUS2 also looks for the moved subunits of every hit, which takes longer.

The index proposes up to 3,000 complexes per query, and the search stops after 150 in a row that do not match. `--exhaustive` aligns all of them.

There is no E-value and no probability for complexes yet. Judge them by the TM-score and the number of chains paired.

## How it compares

![TM-scores of 29 complexes in two states: ICARUS2 with groups of subunits, US-align and Foldseek-Multimer.](figures/complexes-two-states.png)

On these 29 complexes in two states, letting groups of subunits move raises the mean TM-score from 0.85 (US-align, one piece) to 0.96. Pieces that move apart always fit a little better, so read the two numbers together with the groups that were found. When the complex is kept in one piece, US-align is within 0.02 of the best score in all 29 cases and ICARUS2 in 27.

![Computing time for 100 pairs of complexes, and results of a search among 238,965 complexes.](figures/complexes-cost.png)

On 765 pairs of similar complexes, ICARUS2 and US-align reach a TM-score of 0.65 for 98.2 % of the pairs. On a sample of 100 pairs, ICARUS2 needed 54 times less CPU time. Foldseek-Multimer is as fast in its quick mode and reaches 96.9 %.

In the search of 677 complexes against 238,965, ICARUS2 finds 99.8 % of the related complexes listed in the reference. Foldseek-Multimer finds 98.9 % in a clustered database, or 99.1 % with its slower TM-score mode, and 61.6 % in a plain one. ICARUS2 also reports more complexes that the reference does not list (88,533 against 57,003 for the clustered database). The limits of the search, 3,000 complexes and 150 in a row, were set after we had run these queries, so this test is not blind for them.
