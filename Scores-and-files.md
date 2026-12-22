This page explains the scores you need most. [docs/OUTPUT.md](https://github.com/DSIMB/ICARUS2/blob/main/docs/OUTPUT.md) describes every column, file and JSON field.

## Which score answers which question

| Question | Score | How to read it |
|---|---|---|
| Are these two proteins related? | `prob` (or `prob_logodds`) | the homology score: higher is better; it ranks the hits of a search |
| The same, in a database with a [family tree](Family-trees) | `tree` | higher is better; it ranks better than `prob` |
| Could a fit this good happen by chance? | `evalue` | the number of unrelated structures expected to fit as well; small is significant |
| Do they have the same overall shape? | `tm_rigid_max` | above 0.5, usually the same fold |
| How well do they superpose once the pieces can move? | `tm_flex` | 1 is identical; for proteins known to be related |
| Did the movement matter? | `tm_conn` minus `tm_rigid_max` | above 0.1, flexibility explains a clear part of the fit |

`tm_flex` alone never shows that two proteins are related. Pieces that move freely fit somewhere on any protein, and two unrelated domains reach 0.43 in the median.

## The homology score

`prob` combines 34 measures of the alignment: the TM-scores, the contacts kept in both structures, the part of each protein that is covered, the sequence identity and others. Its weights were learned on 19,574 domains of the PDB. It goes from 0 to 1, and a higher value means a likelier relative.

Use its order. Its value is not a calibrated probability: 0.9 does not mean nine chances in ten, because related pairs are not as frequent in your database as in the set it was learned on. When many hits show 1.0000, `prob_logodds`, the same score on a logarithmic scale, still tells them apart.

`prob` exists only for the default mode (`--mode global`). In the other modes, use the E-value.

## The E-value

`evalue` judges the rigid superposition. It compares the score with the scores of unrelated structures that have the same lengths and the same amounts of helix and strand. In a search, it counts the structures of the whole database, at every level. `icarus align` and `icarus pairs` count one structure, unless you give `--db-size`.

`evalue_conn` does the same for the flexible superposition, as long as the pieces can be joined by the chain. If `evalue_conn` is much smaller than `evalue`, the resemblance shows only when the pieces move.

![False positives observed against those expected from the E-values of ICARUS2, Reseek and Foldseek, on three sets.](figures/evalues.png)

We counted the false positives of many queries at a given E-value and compared them with the number that the E-value announces. Over each of these three sets, the ratio is between 0.5 and 1.9 for ICARUS2 and between 13 and 81 for Foldseek. Reseek has fewer false positives than it announces.

This holds for many queries taken together. A single query can behave differently: one chain of 37 residues had 46 false positives where 0.5 were expected, because a short chain with one or two helices matches every copy of the same long helix. The E-values were fitted on chains of 36 to 867 residues with ordinary amounts of helix and strand. For a structure outside these ranges they are an extrapolation, and the column `evalue_basis` says `range`.

## TM-scores

A TM-score is always divided by a length, and the choice changes the number:

| Column | Superposition | Divided by the length of |
|---|---|---|
| `tm_flex` | flexible | the shorter chain |
| `tm_flex_q`, `tm_flex_t` | flexible | structure 1, structure 2 |
| `tm_rigid` | one rigid body | the shorter chain |
| `tm_rigid_max` | one rigid body | the longer chain |
| `tm_conn` | flexible, with pieces that the chain can join | the longer chain |

In the modes `gloloc`, `locglo` and `local`, `tm_flex`, `tm_rigid` and `tm_conn` are divided by the length that the mode defines.

## What the findings mean

The report and the column `findings` describe the alignment with short codes:

| Code | Meaning |
|---|---|
| `CP+`, `CP-` | the pieces follow each other as in a circular permutation |
| `NS+`, `NS-` | the pieces are in another order |
| `hinge:N` | N neighbouring pairs of bodies turned by 10° or more against each other |
| `gain` | flexibility raised the TM-score by 0.1 or more |
| `ins:N`, `ext:N` | N unmatched stretches of 5 residues or more, inside the chain or at its ends |
| `unaligned:N` | N bodies without a residue on the other structure |

After `CP` and `NS`, a plus sign means that the chain could connect the pieces as they are placed. A minus sign means that at least one link would be too long.

These are descriptions of two structures. They do not prove that a protein moves or that evolution permuted it.

## The default columns

`icarus search` writes 26 columns, and `tree` when there is one:

`query`, `target`, `len_q`, `len_t`, `tm_flex`, `tm_flex_q`, `tm_flex_t`, `tm_rigid`, `tm_rigid_max`, `tm_conn`, `n_conn`, `n_bodies`, `n_aligned`, `n_core`, `rmsd_core`, `seq_id`, `peeled`, `bodies`, `conn_peeled`, `conn_bodies`, `ms`, `evalue`, `bits`, `evalue_conn`, `prob`, `prob_logodds`.

`ms` is the computing time in milliseconds, the only column that changes when you repeat a search. `n_core` counts the aligned residues within 5 Å of each other. `peeled` says which structure was cut, and `bodies` gives the residues of each piece in both structures: `1-30:5-34` pairs residues 1 to 30 of the cut structure with 5 to 34 of the other.

More than forty other columns can be added with `--columns`, such as the aligned sequences, the rotation of each body or the names that Foldseek uses. `icarus search --columns help` lists them.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | done, or already done before |
| 1 | error, explained on the last line |
| 2 | wrong option |
| 70 | the GPU failed; type the same command again |
| 130 | interrupted; type the same command again to continue |
