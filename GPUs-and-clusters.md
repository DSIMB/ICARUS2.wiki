## NVIDIA GPUs

```bash
ICARUS_GPU=1 icarus search queries.icdb mydb.icdb -o hits.tsv
```

This works with the build for GPUs, which the [installer](Installation) chooses when it finds a suitable card: RTX 20 series or later, or a data-centre card of the same age (T4, A100, H100), with driver 580 or later. `icarus search` and `icarus cluster` use every card they see; the other commands run on the processor. To choose cards, set `CUDA_VISIBLE_DEVICES=0,1`.

The results are the same as without a GPU, to the last digit (only the column `ms`, the time, differs). You can check it on your card: `ICARUS_GPU=check` computes everything twice and reports any difference.

If there is no usable GPU, ICARUS2 says so and runs on the processor. If the card fails during a search, it stops with the exit code 70, and the same command continues from there.

### What to expect

![Pairs aligned per second with and without a GPU, from 1 to 48 threads, and on one to four nodes.](figures/gpu-and-nodes.png)

The GPU does the heaviest part of the alignment and the processor does the rest, so the gain depends on your machine. In an exhaustive search of SCOPe40, one H100 made ICARUS2 1.7 times faster on a single thread, and 1.15 times faster on the 48 threads of 24 cores. A GPU helps most in a machine with few cores. We have not measured consumer cards. They are slower in double precision, so expect a smaller gain.

## Several machines

Machines that share a folder can share a search. Start the same command on each, and add `--parts`:

```bash
icarus index mydb.icdb      # once, before the others start
icarus search queries.icdb mydb.icdb --fast --parts 128 -o hits.tsv
```

The work is cut into 128 parts. Each process takes a part that nobody has, until none is left, and the last one writes `hits.tsv`, the same file as one machine would write. If a process dies, another takes its part over. To discard the parts aligned so far and start a split search over (for example after a `--pairs` list changed), run it once in a single process with `--discard-parts` before starting the workers. Choose several times more parts than processes, so that all finish together. No MPI and no fast network are needed.

On a cluster with Slurm, one process per node:

```bash
#!/bin/bash
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=48

srun icarus search queries.icdb mydb.icdb --fast --parts 128 -t 48 -o hits.tsv
```

With GPUs, start one process per card:

```bash
#!/bin/bash
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=4
#SBATCH --gres=gpu:4
#SBATCH --cpus-per-task=24

srun bash -c 'CUDA_VISIBLE_DEVICES=$SLURM_LOCALID ICARUS_GPU=1 \
  icarus search queries.icdb mydb.icdb --exhaustive --parts 256 -t 24 -o hits.tsv'
```

In a job array (`#SBATCH --array=1-128`), each task can take one part: `--parts 128 --part $SLURM_ARRAY_TASK_ID`.

On four nodes with 96 cores each, ICARUS2 aligned 4.48 million pairs in 57 seconds, and in 51 seconds with four H100 per node. Four nodes did 94 % of four times the work of one node (85 % with the GPUs).

The default level of `icarus search` cannot be shared this way yet, because each round depends on the results of the one before. Use `--fast` or `--exhaustive`, or divide the queries between jobs.

`icarus cluster` also has `--parts` ([family trees](Family-trees#large-databases)), and `icarus msa` has `--split` ([families](Align-a-family#large-families)).

## Very large databases

`icarus index mydb.icdb --shard-size 500000` writes the index in pieces of 500,000 structures. ICARUS2 reads one piece at a time, so the memory grows much more slowly with the database. The results are the same. For tens or hundreds of millions of structures, `--hub-cap N` (for example `icarus index mydb.icdb --shard-size 1000000 --hub-cap 18000`) caps the posting lists of common keys between `N` and the 2.5 % drop limit by deterministic SplitMix64 hub subsampling, keeping exact global IDF weights and giving the same index whether built in one piece or in shards. With `icarus search --pairs`, `--pairs-by-number` reads 0-based database record numbers instead of names so each record is sought directly by byte offset without scanning the database.

`--exhaustive` is the exception: it keeps the whole database in memory, about 60 KB per structure. ICARUS2 checks the memory and the disk before it starts and stops if they look too small (`--no-resource-check` skips this).
