```bash
icarus align 4AKE 1AKE
```

This compares the open and closed states of adenylate kinase. ICARUS2 downloads both, aligns them in a fraction of a second, and prints a report: the pieces that moved, the scores with and without flexibility, and the alignment residue by residue. `--report brief` gives a shorter summary.

![Adenylate kinase, open and closed. As one rigid body the two lids do not match. ICARUS2 superposes the core and turns each lid.](figures/example-hinge.png)

As one rigid body, the two structures have a TM-score of 0.69. ICARUS2 reaches 0.94 by keeping the core in place, turning the LID domain (residues 117 to 164) by 51° and the AMP-binding domain (32 to 67) by 45°.

The two inputs can be files or identifiers, in any combination. `--chain1`, `--chain2`, `--model1` and `--model2` choose a chain or an NMR model; without them, ICARUS2 takes the first protein chain of the first model.

## Files for the next step

```bash
icarus align 4AKE 1AKE -o results/
```

This writes five files:

| File | Content |
|---|---|
| `4ake_vs_1ake.report.txt` | the report |
| `4ake_vs_1ake.superposed.pdb` | both structures, superposed piece by piece |
| `4ake_vs_1ake.pml` | a PyMOL script that loads and colours them |
| `4ake_vs_1ake.aln.fasta` | the alignment |
| `4ake_vs_1ake.json` | everything, for a program to read |

To look at the result, start PyMOL from inside the folder, because the script opens the PDB file by its name:

```bash
cd results && pymol 4ake_vs_1ake.pml
```

`--formats all` adds a ChimeraX script, Clustal and Stockholm alignments, a table of the paired residues with their distances, a BLAST-like table and a one-line summary. You can also choose, for example `--formats pdb,cxc,pairs`. ICARUS2 does not replace files that exist unless you add `--force`.

## What "flexible" means here

ICARUS2 first divides one structure into Protein Units, compact pieces of a few tens of residues with many contacts inside and few outside. `icarus peel 1AKE` prints them. Neighbouring units that fit the other structure with the same movement stay together and form one rigid body. A new body is added only if it gains more than a piece of its size gains by chance on unrelated proteins, so most pairs of rigid proteins come out as one body. Each structure is cut in turn, and the better of the two results is kept. `--reference 1` or `--reference 2` holds one structure still and cuts the other.

The bodies can follow one another in any order. That covers three situations:

- A hinge: the pieces keep their order, as in adenylate kinase above.
- A circular permutation: the chain starts at another place of the same fold. The two pieces below share one movement, so the cut costs almost nothing.
- Domains in another order, as in ABL1 and CRKL on the [first page](https://github.com/DSIMB/ICARUS2#what-it-does-differently) of the project.

![Concanavalin A and pea lectin, two lectins related by a circular permutation, coloured by the two pieces that ICARUS2 found.](figures/example-permutation.png)

You never have to say which of these you expect. The section FINDINGS of the report names what was found, and the [list of findings](Scores-and-files#what-the-findings-mean) explains the codes.

A body is a piece that moves as a whole in this comparison. It is often a domain, but nothing guarantees it. In the same way, a rotation between two bodies describes two structures and does not prove that the protein has a hinge there.

## When one protein is only part of the other

The default mode already handles a domain inside a longer protein, because `tm_flex` is divided by the length of the shorter chain. The kinase domain of ABL1 (`2HYY`, 263 residues) against the whole protein (`P00519`, 1,130 residues) gives `tm_flex` 0.92, although the rigid score divided by the longer chain is only 0.22.

Three other modes change what has to be aligned from end to end:

| `--mode` | Structure 1 | Structure 2 | The TM-score is divided by the length of |
|---|---|---|---|
| `global` (default) | whole | whole | the shorter chain |
| `gloloc` | whole | best part | structure 1 |
| `locglo` | best part | whole | structure 2 |
| `local` | best part | best part | the matched part |

Use `gloloc` when structure 1 is a domain and structure 2 a longer protein, and you want the rest of the longer protein counted as "outside the hit" instead of as unmatched ends. `locglo` is the reverse, for a long protein against a database of domains. `local` is for two proteins that share a part and differ in the rest. ABL1 and phospholipase C-γ2 have their SH3 and SH2 domains in common:

```bash
icarus align P00519 P16885 --min-plddt 70
icarus align P00519 P16885 --min-plddt 70 --mode local
```

The first command gives a TM-score of 0.36, the second 0.85 over the matched part. The local alignment pairs SH3 with SH3 and SH2 with SH2. It also places three small pieces of the phospholipase elsewhere on ABL1, where they probably mean nothing: look at the size of each body before you draw a conclusion.

Outside the default mode, `prob` and `tree` are not computed, because the homology score was learned on alignments of whole chains. Use the E-value there.

## Predicted models

```bash
icarus align P00519 P46109 --min-plddt 70
```

`--min-plddt 70` leaves out the residues that AlphaFold predicts with a confidence below 70. Without it, long disordered tails lower the scores and can be matched by chance. The option reads the B-factor column, so use it only when both files are predicted models. In an experimental structure, that column holds something else.

## A list of pairs

Write the names of the two structures on each line of a text file:

```
d1mbaa_  d1urva_
d1mbaa_  d1alla_
```

```bash
icarus pairs pairs.tsv --dir structures/ --ext .pdb -o scores.tsv
```

ICARUS2 reads `structures/d1mbaa_.pdb` and so on, each file once, and aligns the pairs on all cores. The table has one line per pair, in the order of your list. `--columns` chooses what it contains (`icarus pairs --columns help` lists the possibilities), and `--format jsonl` or `--format m8` changes the format. `icarus pairs` reads files only: for identifiers, download the structures first.

## Scoring a superposition you already have

```bash
icarus score moved.pdb fixed.pdb
```

The coordinates are used as they are. ICARUS2 pairs the residues in sequence order and prints the TM-score. `--columns all` adds GDT_TS, GDT_HA, the RMSD and the sequence identity.

Every column and file is described in [docs/OUTPUT.md](https://github.com/DSIMB/ICARUS2/blob/main/docs/OUTPUT.md).
