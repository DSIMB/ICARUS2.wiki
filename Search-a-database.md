```bash
icarus search query.pdb structures/
```

The query is a file or an identifier. The target is a folder of structures, or a database made from one. In a terminal, ICARUS2 prints the ten best hits and writes all of them to a table, here `query_vs_structures.tsv`. In a script, name the table yourself with `-o hits.tsv`; without it, the lines go to the standard output.

To try it, download eight proteins from the PDB and search them with the first, the myoglobin of a sea hare:

```bash
mkdir structures
for id in 1MBA 1URV 1B0B 1ECA 2GDM 1DLW 1ALL 1NLS; do
  curl -sS -o structures/$id.cif.gz https://files.rcsb.org/download/$id.cif.gz
done
icarus search 1MBA structures/
```

```
1mba: 8 of 8 rows, best first (by prob_logodds)
  target    prob    evalue  tm_flex  tm_rigid  n_bodies  n_aligned  seq_id  len_t
  1MBA    1.0000  4.18e-47   1.0000    1.0000         1        146   1.000    146
  1URV    1.0000  1.06e-08   0.8629    0.8629         1        146   0.322    154
  1B0B    1.0000  2.08e-08   0.8557    0.8557         1        141   0.266    142
  1ECA    0.9999  3.35e-08   0.8512    0.8512         1        136   0.230    136
  2GDM    0.9986  7.76e-06   0.7642    0.7642         1        142   0.189    153
  1DLW    0.9195  3.50e-04   0.6790    0.6790         1        116   0.130    116
  1ALL    0.7204  1.75e-02   0.5661    0.5661         1        127   0.117    160
  1NLS    0.0001  3.28e-01   0.3116    0.3250         3        106   0.093    237
```

All the hits are in `1mba_vs_structures.tsv`. The first line is the query itself. The next five are globins of a human, a clam, a midge, a lupin and a paramecium. `1ALL` is a light-harvesting protein of a cyanobacterium, a distant relative of the globins with 12 % of identical residues. `1NLS` is a lectin and has nothing to do with them.

Read the column `prob` first: it is the homology score, and the hits are in its order. (The table also has `prob_logodds`, the same score on a scale that tells apart the hits shown with 1.0000.) If the database has a [family tree](Family-trees), a column `tree` is added and gives the order instead; you can also build and apply a family tree to pairwise hit tables from other aligners with `icarus cluster --from-scores` and `icarus rerank` (see [Rerank results from any aligner](Family-trees#rerank-results-from-any-aligner)). `evalue` is the number of unrelated structures expected to fit as well by chance in a database of this size. [Scores and files](Scores-and-files) explains them all.

## Make a database

ICARUS2 turns a folder into a database the first time you search it, and keeps the result in its cache until the folder changes. Making the database yourself is better when you will search it often, when it is large, or when it holds predicted models:

```bash
icarus createdb structures/ mydb.icdb
icarus createdb models/ models.icdb --min-plddt 70
icarus createdb UP000005640_9606_HUMAN_v6.tar human.icdb --min-plddt 70
zstd -dc archive.tar.zst | icarus createdb - other.icdb
```

The third line reads an archive of the [AlphaFold Database](https://alphafold.ebi.ac.uk/download) as it was downloaded, without unpacking it. `--names list.txt` keeps only the structures named in a file. Expect about 8 KB per structure: the 546,223 models of Swiss-Prot take 4.5 GB.

Each file gives one entry, its first protein chain. To have every chain of PDB entries, add `--complexes`. The entries are then called `4hhb:A`, `4hhb:B` and so on, and `icarus search` finds them like any other. The same database serves to [compare complexes](Compare-complexes#search-a-database-of-complexes).

With `--min-plddt 70`, residues predicted with a confidence below 70 are left out. The database remembers the threshold, and `icarus search` applies it to AlphaFold queries too, so that both sides are treated alike.

The first search also builds an index next to the database (`mydb.icx`). `icarus index mydb.icdb` does it in advance. For Swiss-Prot, that takes 90 seconds on 32 threads and 9 GB of disk.

## Choose a level

| Level | What is aligned | When |
|---|---|---|
| `--fast` | the 550 to 1,800 structures that the index finds most like the query | many queries, or a first look |
| default | the best structures of the index, then those that resemble the relatives found, in two rounds | most searches |
| `--exhaustive` | every structure | a folder of a few hundred structures, where it takes a moment, up to databases of some ten thousand |

ICARUS2 never changes the level by itself.

![Relatives found and computing time of the three levels, with LoL-align and Foldseek, on SCOPe40, PDB-test-5k and Swiss-Prot.](figures/search-levels.png)

*(Sensitivity in the middle panel is averaged over the 169 queries with homologs in the 200-query `PDB-test-5k` timing batch; full 4,830-query numbers appear in [Benchmarks](Benchmarks#searching-a-database).)*

| Computing time per query (CPU seconds) | `--fast` | default | `--exhaustive` | LoL-align | Foldseek |
|---|---|---|---|---|---|
| SCOPe40, 11,211 domains, 4 threads | 4.2 | 5.9 | 38.7 | 35.1 | 0.09 |
| Swiss-Prot, 546,223 models, 32 threads | 30.7 | 187 | 5,456 | 193 | 3.1 |

On 32 threads, 99 proteins were searched against Swiss-Prot in 1.6 minutes with `--fast` (3.6 GB RAM) and in 9.7 minutes at the default level (4.1 GB RAM), compared with 10.7 minutes and 6.5 GB for LoL-align. The first search takes longer, because the index has to be read from the disk. The exhaustive level keeps the whole database in memory, 31 GB for Swiss-Prot.

The default level finds distant relatives by going through closer ones. A relative that the index places too low for your query is often a good match of a protein already found, so each round asks the index for the neighbours of up to 40 relatives (more in a large database) and aligns them with your query. To look deeper, raise the number of rounds or of relatives used:

```bash
icarus search query.pdb mydb.icdb --rounds 3 --lenders 80
```

## A domain against whole proteins, or the reverse

The default mode already finds a domain inside a longer protein. With `--mode gloloc`, the query is aligned from end to end and the target only where it matches; with `--mode locglo`, it is the other way round. These modes rank the hits by E-value, because `prob` is learned on whole chains. The page on [aligning two structures](Align-two-structures#when-one-protein-is-only-part-of-the-other) compares the modes.

## Many queries

The query can be a database too. Every structure in it is searched:

```bash
icarus createdb queries/ queries.icdb
icarus search queries.icdb mydb.icdb -o hits.tsv
icarus search mydb.icdb mydb.icdb --fast -o all_against_all.tsv
```

The work done is saved as it goes. If the search is interrupted, by Ctrl-C or by the time limit of a cluster, type the same command again and it continues. If you changed an option in between, ICARUS2 refuses to mix the two results and tells you what differs; `--force` starts over. To use several machines, see [GPUs and clusters](GPUs-and-clusters).

## Choose what you get

```bash
icarus search query.pdb mydb.icdb -o hits.tsv --max-evalue 0.01
icarus search query.pdb mydb.icdb -o hits.tsv --columns query,target,prob,evalue,tm_flex,topology,findings
icarus search query.pdb mydb.icdb -o hits.m8 --format m8
```

`--max-evalue` and `--min-rigid` leave out weak hits. `--columns` chooses the columns, and `icarus search --columns help` lists them, including the names that Foldseek uses (`qstart`, `fident`, `alnlen` and others). The column `findings` says in short whether a hit has a hinge (`hinge:1`) or a circular permutation (`CP+`), so you can look for those:

```bash
awk -F'\t' 'NR == 1 || /CP\+/' hits.tsv
```

`--format jsonl` writes one JSON object per hit, and `--format m8` one BLAST-like line per rigid body.

## What to watch for

- A small helical domain against a protein of 2,000 residues can get a high `prob` by chance. Look at `tm_rigid_max` and at the number of aligned residues.
- A short chain made of one or two helices can match a whole family of long helices. Such hits come by the dozen; count them as one.
- The E-values were fitted on chains of 36 to 867 residues with ordinary amounts of helix and strand. For a structure outside these ranges, the column `evalue_basis` says `range` (ask for it with `--columns`): give the E-value less weight.
