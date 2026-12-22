ICARUS2 compares protein structures that bend, swap their domains, or start at another place in the same fold. It is one program, `icarus`, with a command for each job.

| I want to | Command | Page |
|---|---|---|
| align two structures | `icarus align a.pdb b.cif.gz` | [Align two structures](Align-two-structures) |
| find a domain inside a longer protein | `icarus align domain.pdb protein.pdb --mode gloloc` | [Align two structures](Align-two-structures#when-one-protein-is-only-part-of-the-other) |
| align a list of pairs | `icarus pairs pairs.tsv --dir structures/ --ext .pdb` | [Align two structures](Align-two-structures#a-list-of-pairs) |
| search a folder or a database | `icarus search query.pdb structures/` | [Search a database](Search-a-database) |
| make a database | `icarus createdb structures/ mydb.icdb` | [Search a database](Search-a-database#make-a-database) |
| sort a database into families, which helps later searches | `icarus cluster mydb.icdb` | [Family trees](Family-trees) |
| align a family | `icarus msa family/ -o alignment/` | [Align a family](Align-a-family) |
| align two complexes, and see which subunits moved | `icarus multimer open.cif closed.cif` | [Compare complexes](Compare-complexes) |
| search a database of complexes | `icarus multimer query.cif complexes/` | [Compare complexes](Compare-complexes#search-a-database-of-complexes) |
| use NVIDIA GPUs, or several machines | `ICARUS_GPU=1 icarus search ...`, `--parts` | [GPUs and clusters](GPUs-and-clusters) |

To install it:

```bash
curl -fsSL https://github.com/DSIMB/ICARUS2/releases/latest/download/install.sh | sh
```

[Installation](Installation) explains what this line does and gives the other ways. With nothing to install, the [web server](https://www.dsimb.inserm.fr/ICARUS2) runs the same version.

## Where structures come from

Most commands accept files (`.pdb`, `.ent`, `.cif`, `.mmcif`, also gzipped) and identifiers: a PDB id such as `1AKE`, or a UniProt accession such as `P69905`, for which ICARUS2 takes the model of the AlphaFold Database. MGnify ids give models of the ESM Atlas, which asks for a personal key: get one at [biohub.ai](https://biohub.ai) and put it in the variable `BIOHUB_API_KEY`. Structures fetched by identifier are kept in `~/.cache/icarus`, or in the folder that `ICARUS_CACHE` names. A name that is also a file on your disk is read as the file. `icarus pairs` and `icarus multimer` read files only.

## Before you read the results

Use the homology score, `prob`, to decide whether two proteins are related, or `tree` when the database has a family tree. The flexible TM-score, `tm_flex`, tells how well two related proteins superpose. It is a poor guide to kinship, because small pieces fit somewhere on any protein: between unrelated domains its median is 0.43. [Scores and files](Scores-and-files) has the details.

For predicted structures, add `--min-plddt 70` so that disordered regions do not count.

The [benchmarks](Benchmarks) show how ICARUS2 compares with other programs, including the cases where another one does better. The [FAQ](FAQ) answers the questions we hear most.
