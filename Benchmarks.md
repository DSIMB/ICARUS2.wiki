We compared ICARUS2 2.21.0 with the programs that people use most, on the same files and with the same scoring. This page shows the results, including those where another program does better. "Significant" always means that the 95 % interval of the paired difference (bootstrap over the queries, families or proteins of the set) leaves out zero.

## Where another program does better

- Foldseek and Reseek are faster. On Swiss-Prot, Foldseek needs a tenth of the CPU time of `icarus search --fast`. Reseek aligns a pair of AlphaFold models in 11.7 ms of processor time, against 27.5 for ICARUS2.
- On sets of domains, LoL-align finds slightly more relatives than `--fast` (74 against 71 % on SCOPe40, 84 against 82 % on PDB-test-5k) while using four to eight times the CPU time; on whole AlphaFold chains (`AF-test-2k`), it has a slightly higher mean than default ICARUS2 (82.7 against 82.1 %, not significant; 84.7-85.4 against 84.4 % when both use a family tree). On Swiss-Prot, lowering LoL-align's candidate cap to 2,000 takes half the CPU time of default ICARUS2 at lower sensitivity (93 vs 187 CPU seconds, 60 vs 72 %); under the benchmark settings, default ICARUS2 is slightly faster, uses 37 % less memory and finds +8.4 points more relatives (187 vs 193 CPU seconds, 4.1 vs 6.5 GB, 72 vs 64 %), while `--fast` matches LoL-align statistically (66 vs 64 %) in 6.3× less CPU time.
- TM-align with `-cp` finds more of the residue pairs on synthetic circular permutations (90 against 87 %). The difference is at the limit of significance: it is significant when the pairs are read from the alignment that TM-align prints, and not when they are read from its superposition. On natural permutations it has the higher mean (84 against 80 %), and the difference is not significant. You have to ask for this option; ICARUS2 looks for permutations by itself.
- Flexible FATCAT and flexible KPAX keep repeat units in order more often (90 and 88 against 85 % over all the pairs of repeat proteins, and 91 and 87 against 79 % when the two proteins belong to different folds).
- On the candidate lists made by Foldseek among 99,204 AlphaFold models, KPAX and LoL-align are ahead by 1 to 1.5 points.
- On SCOPe40, if hits between folds of one metafold count as errors, LoL-align ranked by its probability finds slightly more fold relatives than the exhaustive level of ICARUS2 without the tree (23.1 against 22.1 %, significant).
- FoldMason has the better local geometry (MSA-LDDT) on SISYPHUS, 0.48 against 0.45.
- US-align stays within 0.02 of the best TM-score on all 29 complexes in two states when nothing may bend, and ICARUS2 on 27.

## Aligning two structures

![Share of the reference residue pairs found by 13 programs on 15 sets.](figures/benchmarks-pairs.png)

Experts or the construction of the set tell which residues correspond. We superpose the two structures as each program says, read the residue pairs from the superposition in the same way for all, and count how many of the correct pairs are there. A pair of structures that a program does not align counts as zero.

ICARUS2 is first on six of the fifteen sets. On seven others, the difference with the first is not significant. The two exceptions are the synthetic permutations and the repeats of different folds mentioned above. BAliBASE 8 has 400 pairs but only five families, so its margin is uncertain (20 points, with a 95 % interval from 2 to 39).

Some programs print residue pairs that are better than their superposition. On the 39 proteins in two states, LoL-align prints 94.3 % of the correct pairs, slightly more than ICARUS2 (93.8 %), while its superposition brings 80 % together.

One pair takes 20 ms on one core, reading the files included (median on RIPC). TM-align takes 27, US-align 31, LoL-align 41, Foldseek in TM mode 50, flexible KPAX 67 and flexible FATCAT 191.

## Searching a database

![Pairwise relatives ranked before the first false positive, for 9 programs on 11 tests.](figures/benchmarks-search.png)

For each query, we count the relatives that a program ranks above its first false positive. SCOPe, CATH and ECOD say which proteins are related, and the score is the mean over the queries. On SCOPe40, folds that experts group in one metafold, such as the beta propellers, do not count as errors for each other. All rows in this figure are strictly pairwise without family-tree reranking.

- On domain sets, pairwise ICARUS2 and LoL-align are close on PDB domains of unseen folds (84.5 against 84.3 %, no significant difference) and on whole AlphaFold chains (82.1 against 82.7 %, no significant difference), while ICARUS2 leads by +2.0 points on AlphaFold domains (79.6 against 77.6 %), +1.3 points on new PDB-2025 domains (42.8 against 41.5 %), +1.6 points on SCOPe40 superfamilies (75.9 against 74.3 %) and +2.5 points on SCOPe40 folds (34.2 against 31.7 %, and 3.1× Foldseek at 11.0 %).
- On Swiss-Prot (546,223 models), default pairwise ICARUS2 finds 72 % (69 % when same-fold analogs also count as false positives) in 187 CPU seconds per query and 4.1 GB RAM, against 64 % (63 % with analogs as false positives) in 193 CPU seconds and 6.5 GB RAM for LoL-align and 59 % for Foldseek; `--exhaustive` aligns all 546,223 models and finds 75 %.
- Optional UPGMA family-tree reranking is a general database-level post-processor that lifts every tested structural aligner by +2 to +18 points (and can be applied directly to score tables from other aligners with `icarus cluster --from-scores` and `icarus rerank`). See [family trees](Family-trees#what-you-gain) for the symmetric comparison with each program using its own tree, both in-tree and on held-out queries.

## Families and complexes

The results are on the pages [Align a family](Align-a-family#accuracy) and [Compare complexes](Compare-complexes#how-it-compares).

## Computing time

![Sensitivity and computing time of the three levels of ICARUS2, of LoL-align and of Foldseek.](figures/search-levels.png)

| CPU seconds per query (relatives found) | `--fast` | default | `--exhaustive` | LoL-align | Foldseek |
|---|---|---|---|---|---|
| SCOPe40, 4 threads | 4.2 (71 %) | 5.9 (76 %) | 38.7 (75 %) | 35.1 (74 %) | 0.09 (52 %) |
| PDB-test-5k, 32 threads | 8.1 (82 %) | 8.8 (86 %) | 37.4 (86 %) | 33.3 (85 %) | 0.20 (70 %) |
| Swiss-Prot, 32 threads | 30.7 (66 %) | 187 (72 %) | 5,456 (75 %) | 193 (64 %) | 3.1 (59 %) |
| Memory on Swiss-Prot | 3.6 GB | 4.1 GB | 31 GB | 6.5 GB | 3.0 GB |

All programs ran on the same machine (Intel Xeon w5-3435X, 16 cores, 32 threads) with nothing else running. The times come from 119 queries on SCOPe40, 200 on PDB-test-5k and 99 on Swiss-Prot (10 for the exhaustive level). The relatives found are means over 3,566, 169 and 99 queries that have relatives. The memory is the peak for these batches; `--fast` and the default level took 10 GB for a batch of 10 queries on Swiss-Prot. On Swiss-Prot, LoL-align uses 193 CPU seconds (64 %), dropping to 93 CPU seconds at `--max-seqs 2000` (60 %) and 62 CPU seconds when it only realigns Foldseek hits with an E-value below 10. [GPUs and clusters](GPUs-and-clusters#what-to-expect) has the times with GPUs and on several nodes.

## How the tests were kept fair

- No setting was fitted on three search sets (PDB-test-5k, AF-dom-test-8k and AF-test-2k) or on the six sets on the left of the first figure. The files and labels of the search sets were frozen, with their checksums, before the first run. These sets are no longer blind: we have read their results after each new version. The unlabelled structures on which we set the speed of the search held 478 models of AF-test-2k and 1,315 parent models (covering 1,805 domains, plus 5 tuning queries from the same proteins) of AF-dom-test-8k, as well as 999 relatives of domains in AF-dom-test-8k and 135 relatives of domains in PDB-test-5k. On BAliBASE 8, the 39 proteins and the two sets of permutations, we also looked at changes that we did not keep.
- We then looked for anything similar to the search sets among the 60,917 structures that our models were trained on, by sequence and by 3D shape, and kept only the queries without any such relative. On them, ICARUS2 without the tree finds 88 % on PDB-test-5k (631 queries; LoL-align 87 %, Foldseek 74 %), 89 % on AF-dom-test-8k (304 queries; LoL-align 84 %, Foldseek 78 %) and 88 % on AF-test-2k (69 queries; LoL-align 89 %, Foldseek 86 %).
- In the searches among AlphaFold models, ICARUS2, Foldseek and LoL-align left out the residues of confidence (pLDDT) below 70 with their own option, and Reseek read files without these residues.
- LoL-align was given up to 4,000 candidates per query on Swiss-Prot (matching default ICARUS2's candidate budget) and 2,000 on AF-dom-test-8k and AF-test-2k, with no limit on the E-value, which is more than it takes by default.
- The benchmarks ran with a build of 2.21.0 made before a last correction. It changes the E-values of chains shorter than 35 residues, and a few alignments of weak hits (about 0.5 % of the lines of a search of SCOPe40 differ). We searched SCOPe40 again at the default level with the published program: the shares of relatives found are the same to within 0.01 point, with and without the tree.

## Versions

| Program | Version | Options |
|---|---|---|
| ICARUS2 | 2.21.0 | default, unless the text says otherwise |
| Foldseek, Foldseek-Multimer | commit 463739e | default; on Swiss-Prot `-s 9.5 -e 10 --max-seqs 2000` |
| LoL-align | in Foldseek, commit 463739e | `--alignment-type 3`; among AlphaFold models `-s 9.5 -e inf` (`--max-seqs 4000` on Swiss-Prot, `2000` on AF-dom-test-8k and AF-test-2k) |
| Reseek | 3.01 | `-sensitive -stats fold` |
| DALI | DaliLite v5 | |
| TM-align | 20220412 | default and `-cp` |
| US-align | 20260920 | default, `-mm 7` (flexible), `-mm 4` (families), `-mm 1 -ter 0` (complexes) |
| KPAX | 5.1.3 (prints 5.0.5) | default and `-flex` |
| FATCAT 2.0 | 2.0 (C++, commit ef787fe) | rigid (`-r`) and flexible (default) |
| FoldMason | commit dd3c235 | default and `--refine-iters 1000` |
| mTM-align | 20220104 | default |

## The sets

| Set | Content |
|---|---|
| PDB-test-5k | 5,544 PDB domains of folds set aside for the tests |
| AF-dom-test-8k, AF-test-2k | 8,000 domains and 2,000 whole chains of AlphaFold models |
| SCOPe40 | 11,211 domains of SCOPe 2.01 with at most 40 % identity; 3,566 queries |
| PDB-2025 | domains of PDB entries released from 2025 on, classified by ECOD |
| Swiss-Prot | the 546,223 AlphaFold models of Swiss-Prot; 99 queries. A false positive is a protein of another fold |
| HOMSTRAD, SISYPHUS, MALIDUP, MALISAM, RIPC, BAliBASE 8 | published alignments made or checked by hand |
| MALIDUP-ns, MALISAM-ns, bent MALIDUP, HOMSTRAD-cp | the same proteins, reordered, bent or permuted by computer |
| CP-seq | natural circular permutations from CPDB |
| 39 proteins | proteins with two conformations in PDBe-KB |
| RepeatsDB | 1,189 pairs of repeat proteins with the same topology, in different superfamilies. No reference alignment exists, so we count the repeat units superposed in order, a measure of our own |
