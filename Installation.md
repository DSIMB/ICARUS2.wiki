## In one line

```bash
curl -fsSL https://github.com/DSIMB/ICARUS2/releases/latest/download/install.sh | sh
```

Without curl, use `wget -qO- https://github.com/DSIMB/ICARUS2/releases/latest/download/install.sh | sh`.

The script finds out what your machine is and downloads the build made for it (typically under 10 seconds on a standard desktop). It compares the file with its published SHA-256, starts it once, and puts it in `~/.local/bin` (in `/usr/local/bin` if you are root). If that folder is not in your `PATH`, it adds it to the start-up file of your shell (`.bashrc`, `.zshrc`, `.profile`, or a file for fish) and tells you so. The result is one file, `icarus`, which needs nothing else to run.

| Your machine | Build |
|---|---|
| Linux, glibc 2.28 or later (Ubuntu 20.04, Debian 10, RHEL 8 and their successors) | `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu` |
| the same, with an NVIDIA GPU from the RTX 20 series on and driver 580 or later | `x86_64-unknown-linux-gnu-gpu`, `aarch64-unknown-linux-gnu-gpu` |
| Linux, older or without glibc (CentOS 7, Alpine) | `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl` |
| macOS 11 or later | `aarch64-apple-darwin` (Apple Silicon), `x86_64-apple-darwin` (Intel) |
| Windows | the Linux builds, inside WSL: type `wsl --install` in PowerShell, open Ubuntu, and run the line there |

To update, run the line again. To remove ICARUS2, delete `~/.local/bin/icarus`, the folder `~/.cache/icarus`, and in the start-up file of your shell the comment `# ICARUS2` with the line after it (with fish, the file `~/.config/fish/conf.d/icarus.fish`).

### Options

Options go after `sh -s --`:

```bash
curl -fsSL https://github.com/DSIMB/ICARUS2/releases/latest/download/install.sh | sh -s -- --dir ~/bin --gpu
```

| Option | Variable | Effect |
|---|---|---|
| `--dir DIR` | `ICARUS_INSTALL_DIR` | put `icarus` in this folder |
| `--version 2.21.0` | `ICARUS_VERSION` | install this version |
| `--gpu`, `--cpu` | `ICARUS_BUILD` | choose the build with or without GPU support |
| `--no-modify-path` | `ICARUS_NO_MODIFY_PATH=1` | leave the start-up file of the shell alone |
| `--dry-run` | | say what would be installed and from where, and stop |

On a cluster, the login node often has no GPU while the compute nodes do: install there with `--gpu`. That build also runs on machines without a GPU.

### A machine without internet access

On a connected machine, download from the [latest release](https://github.com/DSIMB/ICARUS2/releases/latest) the archives you need, `SHA256SUMS` and `install.sh`. Copy them to a folder of the other machine and type:

```bash
ICARUS_FROM=/path/to/that/folder sh install.sh
```

## By hand

Each archive of the [latest release](https://github.com/DSIMB/ICARUS2/releases/latest) holds the program, its licences and its reference documentation.

```bash
curl -fsSLO https://github.com/DSIMB/ICARUS2/releases/latest/download/icarus-x86_64-unknown-linux-gnu.tar.gz
tar -xzf icarus-x86_64-unknown-linux-gnu.tar.gz
./icarus-*/icarus --version
```

With the [GitHub command line](https://cli.github.com), you can check that a file was built by our workflow from the published code:

```bash
gh attestation verify icarus-x86_64-unknown-linux-gnu.tar.gz --repo DSIMB/ICARUS2
```

macOS blocks programs that a web browser downloaded. If you used one, type `xattr -d com.apple.quarantine icarus-*/icarus` once.

## From source

You need [Rust](https://rustup.rs) 1.89 or later and a C compiler. Compiling from source typically takes 1 to 2 minutes on a modern desktop:

```bash
cargo install --locked --git https://github.com/DSIMB/ICARUS2 icarus
```

Inside a clone of the repository, `scripts/smoke_test.sh` runs every command offline on the bundled test structures in under 5 seconds and prints `all good`.

### With GPU support

The build needs the CUDA 13 headers and libclang, but no GPU. Conda provides both without root access:

```bash
git clone https://github.com/DSIMB/ICARUS2.git
cd ICARUS2
micromamba create -n cuda13 -c nvidia -c conda-forge \
  cuda-driver-dev=13.2* cuda-cudart-dev=13.2* cuda-crt-dev_linux-64=13.2* libcurand-dev libclang
micromamba activate cuda13
export CUDA_HOME="$CONDA_PREFIX" LIBCLANG_PATH="$CONDA_PREFIX/lib" CUDA_TOOLKIT_TARGET_DIR=x86_64-linux
cargo build --release --features gpu
```

On ARM processors, write `cuda-crt-dev_linux-aarch64` and `sbsa-linux`. The program is `target/release/icarus`. [GPUs and clusters](GPUs-and-clusters) explains how to use it.

## If something goes wrong

- **`icarus: command not found`** right after the installation: open a new terminal, or type the line that the installer printed.
- **Another program answers to `icarus`**: `command -v icarus` shows which one your shell finds. Put the folder of ICARUS2 earlier in your `PATH`.
- **The GPU build was not chosen**: the installer says why. Most often the driver is older than version 580. Update it and run the line again.
- Anything else: please [open an issue](https://github.com/DSIMB/ICARUS2/issues) with what the installer printed.
