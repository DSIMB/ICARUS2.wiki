```bash
icarus msa globins/ -o alignment/
```

`icarus msa` aligns all the structures of a folder. It also takes files, identifiers, text files that list paths, and databases (with `--names list.txt` to keep only some of their structures). It writes to the folder that you give with `-o`:

| File | Content |
|---|---|
| `msa.fasta` | the alignment |
| `msa.a3m` | the alignment for programs that read A3M, such as profile search or structure prediction |
| `msa.pdb` | the structures superposed, one model each |
| `msa.pml` | a PyMOL script: type `cd alignment && pymol msa.pml` |
| `msa.report.txt` | scores of the alignment and of each structure |
| `msa.json` | everything, for a program to read |

`--formats all` adds Clustal, Stockholm, a ChimeraX script, a table of the members and the alignment reduced to the well-superposed columns. Above 10,000 structures, ICARUS2 writes the report, the A3M file and the table only; ask for the FASTA file with `--formats report,a3m,members,fasta`.

The report has one line per structure. Two columns help you to find intruders: `cov%`, the share of the consensus that the structure covers, and `evalue`, the E-value of its kinship with at least one other member of the set.

## Two methods

By default, ICARUS2 builds a consensus model of the family from a few structures and aligns every structure to this model. All rows keep the order of the sequence. Use it whenever the members have their domains in the same order, which is the usual case.

With `--method star`, one structure stays fixed and all others are aligned to it, pieces in any order. Use it when some members are circular permutations or have swapped domains:

```bash
icarus msa lectins/ -o alignment/ --method star
icarus msa lectins/ -o alignment/ --center d1nls__
```

Without `--center`, ICARUS2 compares all the structures with one another to choose the center (a sample of 1,000 when there are more), which takes longer than the alignment itself in large sets. In the rows of rearranged members, the residues follow the order of the center. Programs that expect plain sequences will misread those rows. The JSON file says which residue stands in each column.

| | default | `--method star` |
|---|---|---|
| Hinges between domains | yes | yes |
| Permuted or swapped domains | no | yes |
| Number of structures | tested up to 100,000 | a few hundred, or more with `--center` |
| Structures of several folds mixed together | sorted into several models (above 64 structures) | all aligned to the one center |

## Accuracy

![Accuracy of multiple alignments on HOMSTRAD, MALIDUP, MALISAM and SISYPHUS, and on sets with changed orders.](figures/msa-accuracy.png)

The left panel counts the pairs of residues that experts placed in the same column and that each program also places together. ICARUS2 finds 93.0 % of them on the families of HOMSTRAD (FoldMason 90.0 %) and 82.7 % on the difficult sets of SISYPHUS (mTM-align 78.7 %).

The middle panel judges the local geometry of the aligned columns without any reference. ICARUS2 and FoldMason are close there, and FoldMason is ahead on SISYPHUS (0.48 against 0.45).

The right panel shows sets with permutations or swapped domains. Of the methods shown, only `--method star` can put pieces in another order, and it finds more than 80 % of the pairs.

## Large families

![Time and memory of ICARUS2 and FoldMason from 6 to 100,000 structures, each with the number of threads that suits it best, up to 32.](figures/msa-scale.png)

On 32 threads, 100,000 proteins take 32 seconds (short-chain dehydrogenases) or 87 seconds (LysR-type regulators) and about 0.5 GB of memory. FoldMason, with its pre-clustering for large sets, takes 278 and 718 seconds and about 10 GB.

The work can be shared between machines. The result is the one that a single machine gives for a set above 10,000 structures: the report, the A3M file and the table of members (add `--formats report,a3m,members,fasta` to the first command for the FASTA file).

```bash
# Build the model and divide the structures in 100 parts
icarus msa family/ -o alignment/ --split 100
# Align each part, from 1 to 100, on any machine and in any order
icarus msa --part 1 -o alignment/
# Write the alignment
icarus msa --join -o alignment/
```
