A search normally judges each hit alone: how well does this structure fit the query? When a hit is distant, its relatives in the database can help to decide. `icarus cluster` sorts a database into families and joins them into a UPGMA tree, once. Every later search of that database then scores each hit by the mean of its direct similarity and its branch similarity.

```bash
icarus cluster mydb.icdb
icarus search query.pdb mydb.icdb -o hits.tsv
```

The search finds the tree next to the database by itself. It adds a column `tree` and ranks the hits by it. Nothing else changes: the alignments, the other columns and the computing time stay the same. `--no-tree` gives the search without it. The column exists in the default mode (`--mode global`) and in the table format.

Because the UPGMA tree algorithm uses only sparse pairwise similarity scores and a random-pair background floor, it is a general post-processing layer rather than an ICARUS2-only score: you can run the exact same tree building and reranking on hit tables from Foldseek, LoL-align, DALI, TM-align or KPAX via [`icarus cluster --from-scores` and `icarus rerank`](#rerank-results-from-any-aligner).

## What you gain

![Pairwise versus own-tree sensitivity across five all-against-all benchmarks for ICARUS2 and competing structural aligners.](figures/tree-gain.png)

Applying the identical UPGMA tree-reranking algorithm lifts **every** tested structural aligner across all five all-against-all benchmarks (+2 to +18 percentage points):

- **ICARUS2 + own tree ranks first on four of five benchmarks:** `PDB-test-5k` (91.2 % vs 89.4 % for two-stage `LoL-align + tree` and 89.0 % for exhaustive bit-score `Foldseek + tree`), `AF-dom-test-8k` (85.5 % vs 82.7 % for `Foldseek + tree` and 81.8 % for `LoL-align + tree`), `PDB-2025` ECOD X-group (48.3 % vs 47.0 % for `KPAX + tree` and 46.5 % for `LoL-align + tree`), and `SCOPe40` remote folds under consensus metafolds (50.3 % vs 48.2 % for `TM-align + tree`, 44.1 % for `LoL-align + tree`, 38.3 % for `DALI + tree` and 27.7 % for `Foldseek + tree`).
- **On whole AlphaFold chains (`AF-test-2k`),** where pairwise LoL-align has a slight edge, tree reranking preserves that ordering: `LoL-align (prob) + tree` (85.4 %) and exhaustive bit-score `Foldseek + tree` (84.7 %) sit slightly above `ICARUS2 + tree` (84.4 %; statistically tied at the fold-group level).
- **Held-out queries (never seen by the tree):** removing the query proteins from the database and its tree preserves nearly all of the tree gain across every aligner:

| Held-out benchmark | `ICARUS2` pairwise → + tree | Competing aligners pairwise → + own tree |
|---|---|---|
| `PDB-test-5k` (726 domains) | 86.5 → **92.7 %** (default 86.2 → 91.9 %) | LoL-align 86.5 → 91.4 %, Foldseek (bits) 81.7 → 90.5 %, Reseek 76.3 → 79.7 % |
| `AF-dom-test-8k` (1,083 domains) | 80.4 → **86.0 %** (default 80.5 → 86.0 %) | Foldseek (bits) 76.2 → 82.9 %, LoL-align 78.0 → 82.0 %, Reseek 71.6 → 75.1 % |
| `AF-test-2k` (437 chains) | 81.4 → 83.2 % (1-stage 83.9 %) | **LoL-align (prob)** 81.5 → **83.6 %**, Foldseek (bits) 79.1 → 82.6 %, Reseek 76.6 → 78.8 % |
| `PDB-2025` (365 domains, ECOD X) | 48.0 → **53.1 %** | KPAX 45.1 → 52.2 %, LoL-align 46.2 → 50.7 % (prob 51.2 %), DALI 43.5 → 47.3 % |
| `SCOPe40`, folds (689 domains) | 33.7 → **47.3 %** (default 34.9 → 46.0 %) | TM-align 30.1 → 44.6 %, LoL-align 32.6 → 43.7 %, DALI 25.8 → 36.4 %, Foldseek (bits) 16.7 → 28.5 % |

- **Full Swiss-Prot (546,223 models):** indexed search at proteome scale is limited mainly by candidate prefiltering, so adding the 546k tree yields a modest +1.1 points for default ICARUS2 (72.1 → 73.2 %; exhaustive 75.5 → 77.2 %) and a comparable +0.3 to +1.6 points when transferring the prebuilt tree to competitor scores (`LoL-align` 63.7 → 64.0 %, `Foldseek` 59.2 → 59.5 %, `Reseek` 52.5 → 54.0 %).

## Rerank results from any aligner

`icarus cluster --from-scores` builds a standard `.ict` family tree directly from any aligner's pairwise similarity TSV (plain or `.gz`), and `icarus rerank` scores and re-sorts query hits against any `.ict` file without needing an `.icdb` database.

### 1. Build a tree from pairwise scores (`icarus cluster --from-scores`)

```bash
# LoL-align (headered TSV, 1-stage UPGMA, default --top-k 200 and --sym avg)
icarus cluster --from-scores lolalign_all_vs_all.tsv \
    --score-col lolscore -o lolalign.ict

# LoL-align (2-stage families -> representatives -> upper tree, dual coverage threshold)
icarus cluster --from-scores lolalign_all_vs_all.tsv \
    --score-col logit_prob --fam-thresh 8.0 \
    --cov-col qtmscore,ttmscore --cov-min 0.5 \
    -o lolalign.ict --clusters lolalign.clusters.tsv

# Foldseek (headerless 12-column .m8 or .m8.gz, bit score in 0-based col 11, explicit floor)
icarus cluster --from-scores foldseek_all_vs_all.m8.gz \
    --no-header --score-col 11 --floor 0.0 -o foldseek.ict

# KPAX (headered TSV, G-Score) or DALI (Z-score)
icarus cluster --from-scores kpax_all_vs_all.tsv --score-col G-Score -o kpax.ict
icarus cluster --from-scores dali_all_vs_all.tsv --score-col z_score --floor 0.0 -o dali.ict
```

Key options for `--from-scores`:

| Option | Meaning |
|---|---|
| `--query-col`, `--target-col` | Query and target column names or 0-based indices (default: `query` / `target` if present, else `0` / `1`) |
| `--score-col` | Similarity score column name or 0-based index, higher = more similar (default: `score` or `prob_logodds`, else `2`) |
| `--no-header` | Input file has no header row (columns are 0-based indices) |
| `--fam-thresh <SCORE>` | Enable 2-stage clustering by merging families down to this mean score before upper-tree average linkage (omitted: 1-stage UPGMA) |
| `--cov-col <COL>`, `--cov-min <VAL>` | Coverage column(s) for `--fam-thresh` (two comma-separated columns take their minimum, e.g. `qtmscore,ttmscore`; default `--cov-min 0.5`) |
| `--floor <SCORE>` | Background floor for unmeasured pairs (default: median of 3,000 deterministic random pairs) |
| `--top-k <N>`, `--sym <avg\|max\|min>` | Keep top `N` symmetrized neighbours per structure (default `200`, `0` keeps all) and how `(u,v)` and `(v,u)` are combined (default `avg`) |
| `--names <FILE>`, `--clusters <FILE>` | Restrict the tree to structures listed in a file; write family representatives to a TSV |

### 2. Rerank search hits (`icarus rerank`)

`icarus rerank` appends a `tree` column (`(s + T) / 2`) and re-sorts each query's hits descending by `tree` score (use `--no-sort` to preserve input order, or `-` to read hits from standard input):

```bash
# External queries against a precomputed tree (default: external placement)
icarus rerank query_hits.tsv lolalign.ict --score-col lolscore -o reranked.tsv

# Headerless Foldseek .m8(.gz) hits
icarus rerank foldseek_hits.m8.gz foldseek.ict \
    --no-header --score-col 11 -o foldseek_reranked.m8

# All-against-all database hits where queries belong to the tree (--in-tree)
icarus rerank all_vs_all.tsv kpax.ict --score-col G-Score --in-tree -o kpax_reranked.tsv

# Existing ICARUS2 search TSV (without needing the .icdb; auto-detects prob_logodds)
icarus rerank search_no_tree.tsv db.ict -o search_reranked.tsv
```

## When to build one

Build a tree for a database that you search again and again: a classification such as SCOPe or ECOD, a proteome, the structures of your laboratory. It takes 1.5 to 4 CPU seconds per structure. The 11,211 domains of SCOPe40 took under 10 minutes on 32 threads, and the 546,223 models of Swiss-Prot 6.5 hours on 70 threads.

You do not need one for a few searches in a folder. A tree has a cost of another kind too: by favouring whole branches, it can lower a single hit from another fold. If you look for resemblances between different folds, compare with `--no-tree`.

## The families

`icarus cluster` also writes the families, in `mydb.clusters.tsv`. Each line has the representative of a family and one of its members. Here are the first lines of a family of seven haemoglobins in SCOPe40, with two chains from a ray and one from a hagfish:

```
representative	member
d1cg5a_	d1cg5a_
d1cg5a_	d1cg5b_
d1cg5a_	d1it2a_
```

Structures are put in the same family when they superpose well over both of their lengths (`tm_flex` of at least 0.5 by each) and when the homology scores inside the family are high on average. You can use the first column as a non-redundant set of structures.

## How it works

1. On an `.icdb` database, each structure is aligned with the 100 structures that the index finds most like it; 3,000 pairs taken at random set the background floor for unrelated structures. (With `--from-scores`, the neighbours and background floor come directly from your pairwise score file, or from `--floor`.)
2. In 2-stage mode (default on `.icdb`, or with `--fam-thresh` under `--from-scores`), structures are grouped into families by average linkage and each family gets a representative: the member that resembles the others most.
3. The families are compared through their representatives, and average linkage goes on until one tree holds everything. (Under `--from-scores` without `--fam-thresh`, single-stage average linkage builds the tree directly.)

In a search or `icarus rerank` run, `tree` is the mean of two numbers: the pairwise score of the hit, and the average similarity between the branch of the query and the branch of the hit. A query that is not in the database is placed in the tree from its own hits, and the tree itself is left as it was.

A tree built from an `.icdb` belongs to one state of that database: if the database changes, `icarus search` refuses the old tree and tells you how to build it again. Trees built with `--from-scores` are standalone `.ict` files used with `icarus rerank`.

## Large databases

Several machines can share the work. Build the index first, then start the same command on each machine:

```bash
icarus index large.icdb
icarus cluster large.icdb --parts 256
```

One of them leads, and another takes over if it stops. When all have finished, `icarus cluster large.icdb --remove-build-files` deletes the temporary files. Add `--parts-only` on machines with little memory: they help with the alignments and never lead. The build can be interrupted and continued by typing the same command again.
