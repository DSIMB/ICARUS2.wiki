## Results

### Two unrelated proteins have a TM-score of 0.45. Is that a mistake?

No. `tm_flex` lets the pieces of a protein move on their own, and small pieces fit somewhere on any protein. Between unrelated domains it reaches 0.43 in the median. To know whether two proteins are related, read the homology score `prob`, or `tree` if the database has one. `tm_flex` is meant for proteins that you already know to be related.

### Which column should I sort by?

None: the hits are sorted already. The order follows `tree` when the database has a family tree, `prob_logodds` otherwise, and the E-value in the modes where `prob` does not exist.

### Why is `prob` written NA?

You used `--mode gloloc`, `locglo` or `local`. `prob` was learned on alignments of whole chains, so it is not given for partial ones. Use `evalue`.

### Why do I see only one chain of my PDB file?

`align`, `search` and `createdb` read the first protein chain of a file. Choose another with `--chain1` and `--chain2` in `align`, or with `--chain` for the query of `search`. To put every chain in a database, use `icarus createdb --complexes`. To compare whole assemblies, use `icarus multimer`.

### Can I trust the bodies to be domains?

They are the pieces that move as a whole in this comparison. They often agree with domains, but the same protein can be cut in another way against another partner. For the division of one protein into Protein Units, use `icarus peel`.

## Predicted models

### Should I use `--min-plddt 70`?

Yes, for AlphaFold and ESMFold models. Disordered regions make the chain longer, which lowers the scores, and they are matched by chance. Give the option to `createdb`; `search` then applies the same threshold to AlphaFold queries by itself. For `align`, use it only when both structures are predictions.

### `align` says that fewer than 10 residues are left after masking

The B-factor column of one file does not hold a confidence between 0 and 100. Experimental structures store something else there, and some prediction programs write values between 0 and 1. Leave the option out for an experimental structure. For a model with values between 0 and 1, give the threshold on that scale: `--min-plddt 0.7`.

## Speed and memory

### Which level should I use?

The default one, in most cases. Take `--fast` for thousands of queries, and `--exhaustive` for small databases. [Search a database](Search-a-database#choose-a-level) has the times and the results of each.

### How much memory do I need?

In Swiss-Prot (546,223 models), 4 to 10 GB with `--fast` or at the default level, and 31 GB with `--exhaustive`. A batch of 99 queries took 4 GB, and a batch of 10 took 10 GB. For tens of millions of structures, [divide the index](GPUs-and-clusters#very-large-databases).

### Why is the GPU not used?

ICARUS2 uses it only when you set `ICARUS_GPU=1`, only in `search` and `cluster`, and only with the build for GPUs. Start a search with `ICARUS_GPU=1` and read its first lines: they name the card, or say why the search runs on the processor. The driver must be version 580 or later.

### Will you publish the results for the AlphaFold Database?

Precomputed databases, indexes, family trees, Protein Unit boundary tables, family alignments and all-against-all searches across 49 monomer databases (`7,022,165` structures: the PDB, Swiss-Prot, `BFVD v3` with `5.40` million viral structures, and `46` reference proteomes) plus `250,651` PDB biological assemblies (`437` files, `491 GiB`, with `SHA256SUMS`) are available at [www.dsimb.inserm.fr/ICARUS2/downloads](https://www.dsimb.inserm.fr/ICARUS2/downloads) (see [Pre-computed data and benchmark archive](https://github.com/DSIMB/ICARUS2#pre-computed-data-and-benchmark-archive)).

## Files

### ICARUS2 refuses to write my output file

The file exists. Choose another name, or add `--force` to replace it.

### It says that the settings differ

The output file belongs to an earlier search with other options or another database, finished or not. Type the first command again to continue it, choose another name, or add `--force` to start over. A folder that gained or lost a structure counts as another database.

### It says that the index or the tree belongs to another database

The database was made again after its index or its tree. Build them again with `icarus index mydb.icdb --force` and `icarus cluster mydb.icdb --force`.

### How do I open the superposition?

Go into the output folder, then `pymol *.pml`, or `chimerax *.cxc` if you asked for `--formats all`. The structures are in one PDB file, `*.superposed.pdb`, which any viewer opens: chain A is structure 1 and chain B is structure 2.

### Can I use it offline?

Yes, with files. Only identifiers (PDB, UniProt, MGnify) need the internet, the first time. They are then kept in `~/.cache/icarus`, or in the folder that `ICARUS_CACHE` names.

### What are the files `.lock`, `.meta.json` and `.verified` next to my results?

Notes that ICARUS2 writes for itself. `hits.tsv.meta.json` records the options of the search and how far it got, `hits.tsv.lock` keeps two searches from writing the same file, and `mydb.icdb.verified` says that the database was checked. You can delete them when you have finished.

## The project

### What changed since ICARUS (2023)?

The first ICARUS was a Python program that called several others, and needed more than a minute per pair of proteins. ICARUS2 is a new program written in Rust, with no dependency to install. It takes 20 ms per pair, chooses the number of pieces by itself, and adds searches, family trees, alignments of whole families and complexes.

### Can I use it in my own program or web site?

Yes. ICARUS2 is free software under the GNU GPL, version 3 or later. You can run it for any purpose. If you distribute a program that contains its code, that program must have the same licence. The [web server](https://www.dsimb.inserm.fr/ICARUS2) also has a [REST API](https://www.dsimb.inserm.fr/ICARUS2/api) and an [MCP server](https://www.dsimb.inserm.fr/ICARUS2/api/mcp).

### How do I cite it?

See [the citation](https://github.com/DSIMB/ICARUS2#citation) on the first page.

### I found a bug

Please [open an issue](https://github.com/DSIMB/ICARUS2/issues) with the command, what ICARUS2 printed, and the structures if you can share them.
