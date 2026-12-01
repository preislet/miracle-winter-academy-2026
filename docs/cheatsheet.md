---
description: Terminal, Git, GitHub, Conda, Python, AnnData/Scanpy, R and Claude Code commands used during the MIRACLE Winter Academy 2026.
---

# Cheat sheet

The commands we use during the week, on one page. Words in `<angle brackets>` are placeholders:
replace them, including the brackets. Print the page with ++ctrl+p++ / ++cmd+p++.

!!! tip "The review loop: use it every time an AI agent touches your code"
    1. `git add . && git commit -m "Before agent"` saves a checkpoint.
    2. Let the agent work.
    3. `git diff` shows exactly what changed. Read it.
    4. Keep it with `git add . && git commit -m "<what changed>"`, or throw it away with `git restore .`

## Terminal

Use Terminal on macOS, your terminal app on Linux, and **Git Bash** on Windows.

| Command | What it does |
|---|---|
| `pwd` | Show the folder you are in |
| `ls` / `ls -la` | List files / including hidden files, with details |
| `cd <folder>` | Go into a folder |
| `cd ..` / `cd ~` / `cd -` | Go up one level / home / back to the previous folder |
| `mkdir -p <folder>` | Create a folder, including missing parent folders |
| `cp <file> <copy>` / `cp -r <dir> <copy>` | Copy a file / a folder |
| `mv <old> <new>` | Move or rename |
| `rm <file>` / `rm -r <folder>` | Delete. **There is no undo and no trash bin.** |
| `cat <file>` / `head -n 20 <file>` | Print a whole file / its first 20 lines |
| `less <file>` | Scroll through a file (++q++ quits) |
| `which <command>` | Where is this program? Useful for "command not found" |
| `history` | Commands you ran before |

| Key | What it does |
|---|---|
| ++tab++ | Complete a file or command name. Press twice to list the options |
| ++arrow-up++ / ++arrow-down++ | Previous / next command |
| ++ctrl+c++ | Stop the running command |
| ++ctrl+l++ | Clear the screen |
| ++ctrl+r++ | Search earlier commands |

## Git

| Command | What it does |
|---|---|
| `git init` | Turn the current folder into a repository |
| `git clone <url>` | Download a repository |
| `git status` | What changed, and what is staged? **Run it often.** |
| `git add <file>` / `git add .` | Stage one file / everything |
| `git commit -m "<message>"` | Save a checkpoint of the staged changes |
| `git diff` | Changes not yet staged |
| `git diff --staged` | Changes staged for the next commit |
| `git log --oneline --graph --all` | Compact history of all branches |
| `git show <commit>` | What one commit changed |
| `git restore <file>` | Discard uncommitted changes in a file. **Cannot be undone.** |
| `git restore --staged <file>` | Unstage a file but keep the changes |
| `git revert <commit>` | Undo a commit by adding a new, opposite commit |
| `git switch -c <branch>` | Create a branch and switch to it |
| `git switch <branch>` | Switch to an existing branch |
| `git branch` | List branches |
| `git merge <branch>` | Merge a branch into the current one |
| `git branch -d <branch>` | Delete a merged branch |
| `git push` / `git pull` | Send commits to / get commits from GitHub |
| `git push -u origin <branch>` | Push a new branch for the first time |
| `git stash` / `git stash pop` | Put uncommitted changes aside / bring them back |

**Worktrees** let you run several AI agents in parallel, each in its own folder and branch
(Advanced track):

| Command | What it does |
|---|---|
| `git worktree add ../<folder> -b <branch>` | New folder with a new branch from the same repository |
| `git worktree list` | Show all worktrees |
| `git worktree remove ../<folder>` | Remove a worktree when you are done |

## GitHub access (limited token)

Full step-by-step guide: [Connecting to GitHub safely](workshops/git.md#connecting-to-github-safely).

| Step | What to do |
|---|---|
| 1 | github.com → **+** → *New repository* → `miracle-academy`, Private, empty |
| 2 | Profile picture → *Settings* → *Developer settings* → *Fine-grained tokens* → *Generate new token*: **7 days**, *Only select repositories* → `miracle-academy`; *Permissions* → **+ Add permissions** → **Contents**, then *Access* → **Read and write** (Advanced: also **Workflows**, Read and write) |
| 3 | `git config --global credential.https://github.com.useHttpPath true` |
| 4 | `git remote add origin https://github.com/<you>/miracle-academy.git` |
| 5 | `git push -u origin main`. Username: your GitHub username, Password: **paste the token** |

New token after 7 days: repeat step 2, then `git push` again.

!!! danger "Never run `gh auth login` in the course account"

## Conda

On Windows, run these in **Git Bash** (after `conda init bash`, see [Python and Conda](prerequisites/python-conda.md)).

| Command | What it does |
|---|---|
| `conda env list` | List environments. `*` marks the active one |
| `conda activate miracle` / `conda deactivate` | Switch the course environment on / off |
| `conda env create -f environment.yml` | Create an environment from a file |
| `conda env update -n miracle -f environment.yml --prune` | Update it after the file changed |
| `conda create -n <name> python=3.12` | New empty environment |
| `conda install -c conda-forge <package>` | Install a package into the active environment |
| `conda list` | Packages in the active environment |
| `conda run -n miracle <command>` | Run one command inside an environment without activating it |
| `conda env export --from-history > environment.yml` | Save what you installed, for others to recreate |
| `conda env remove -n <name>` | Delete an environment |

## Python

| Command | What it does |
|---|---|
| `python <script>.py` | Run a script |
| `python -i <script>.py` | Run a script, then stay in Python to inspect variables |
| `which python` | Which Python runs? It should point into the `miracle` environment |
| `jupyter lab` | Start JupyterLab in your browser |
| `help(<object>)` / `type(<object>)` / `dir(<object>)` | Documentation / type / attributes of an object |

!!! tip "Reading a traceback"
    Read Python errors **from the bottom up**. The last line says *what* went wrong; the lines
    above say *where*. Look for the first line that points to your own file.

## AnnData and Scanpy

```python
import anndata as ad
import numpy as np
import pandas as pd
import scanpy as sc
```

### The AnnData object

| AnnData | What it holds | In R (`SingleCellExperiment`) |
|---|---|---|
| `adata.X` | main matrix, **cells x genes** (often sparse) | `assay(sce)`, but **genes x cells** |
| `adata.obs` | data frame, one row per cell | `colData(sce)` |
| `adata.var` | data frame, one row per gene | `rowData(sce)` |
| `adata.layers["counts"]` | more matrices of the same shape | `assay(sce, "counts")` |
| `adata.obsm["X_umap"]` | per-cell embeddings (PCA, UMAP, scVI) | `reducedDim(sce, "UMAP")` |
| `adata.obsp["connectivities"]` | cell x cell graphs (neighbours) | no direct equivalent |
| `adata.uns` | anything else: colours, parameters, results | `metadata(sce)` |
| `adata.raw` | a frozen copy of all genes (e.g. before HVG subsetting) | no direct equivalent |

### Look and select

| Code | What it does |
|---|---|
| `adata` | Summary: size and the keys of every slot |
| `adata.shape`, `adata.n_obs`, `adata.n_vars` | Cells x genes / number of cells / number of genes |
| `adata.obs_names`, `adata.var_names` | Cell barcodes / gene symbols |
| `adata.obs.head()`, `adata.obs["leiden"].value_counts()` | First rows of the cell table / cells per cluster |
| `adata[:100]`, `adata[:, ["CD3E", "LYZ"]]` | First 100 cells / two genes (cells, genes) |
| `adata[adata.obs["n_genes_by_counts"] > 200]` | Cells that pass a condition |
| `sub = adata[mask].copy()` | Keep a subset to work on: **always `.copy()`**, a subset is only a view |
| `adata[:5, "CD3E"].X.toarray()` | Values as a normal (dense) array |
| `np.asarray(adata.X.sum(axis=1)).ravel()` | Per-cell sums of a sparse matrix (`axis=0`: per gene) |
| `sc.get.obs_df(adata, keys=["CD3E", "leiden"])` | Genes and obs columns as one data frame |
| `adata.var_names_make_unique()` | Fix duplicated gene symbols |
| `ad.concat({"a": a, "b": b}, label="batch", index_unique="-")` | Stack two datasets, recording where each cell came from |
| `adata.write_h5ad("x.h5ad")`, `sc.read_h5ad("x.h5ad")` | Save / load everything in one file |
| `sc.read_10x_mtx(folder)`, `sc.read_10x_h5(file)` | Read 10x Genomics output |

### A standard workflow

| Step | Code |
|---|---|
| Keep raw counts | `adata.layers["counts"] = adata.X.copy()` |
| QC metrics | `adata.var["mt"] = adata.var_names.str.startswith("MT-")` (mouse: `"mt-"`), then `sc.pp.calculate_qc_metrics(adata, qc_vars=["mt"], percent_top=None, log1p=False, inplace=True)` |
| Look at QC | `sc.pl.violin(adata, ["n_genes_by_counts", "total_counts", "pct_counts_mt"], multi_panel=True)` |
| Filter | `sc.pp.filter_cells(adata, min_genes=200)`, `sc.pp.filter_genes(adata, min_cells=3)`, or a mask + `.copy()` |
| Normalise | `sc.pp.normalize_total(adata, target_sum=1e4)` then `sc.pp.log1p(adata)` |
| Variable genes | `sc.pp.highly_variable_genes(adata, n_top_genes=2000)` (two batches: `batch_key="batch"`) |
| PCA | `sc.tl.pca(adata, n_comps=50)`, then `sc.pl.pca_variance_ratio(adata, log=True)` |
| Neighbour graph | `sc.pp.neighbors(adata, n_neighbors=15, n_pcs=10)` (scVI: `use_rep="X_scVI"`) |
| UMAP | `sc.tl.umap(adata)`, `sc.pl.umap(adata, color=["leiden", "CD3E"])` |
| Clusters | `sc.tl.leiden(adata, resolution=0.5, flavor="igraph", n_iterations=2)` |
| Marker genes | `sc.tl.rank_genes_groups(adata, "leiden", method="wilcoxon")`, `sc.get.rank_genes_groups_df(adata, group="0")` |
| Check markers | `sc.pl.dotplot(adata, {"T cells": ["CD3E"], "B cells": ["MS4A1"]}, groupby="leiden")` |
| Annotate | `adata.obs["cell_type"] = adata.obs["leiden"].map({"0": "T cells", ...}).astype("category")` |
| Compare two labelings | `pd.crosstab(adata.obs["leiden"], adata.obs["cell_type"])` (like `table()` in R) |

### scvi-tools (Advanced)

| Code | What it does |
|---|---|
| `import scvi; scvi.settings.seed = 0` | Load scvi-tools, make training reproducible |
| `scvi.model.SCVI.setup_anndata(adata, layer="counts", batch_key="batch")` | Tell scVI where the **raw counts** and the batch are |
| `model = scvi.model.SCVI(adata, n_latent=10)` | Create the model |
| `model.train(max_epochs=200, accelerator="cpu")` | Train (minutes on a laptop CPU) |
| `model.save("models/scvi", overwrite=True)`, `scvi.model.SCVI.load("models/scvi", adata=adata)` | Save / reload, so you train only once |
| `adata.obsm["X_scVI"] = model.get_latent_representation()` | The integrated latent space: use it for neighbours and UMAP |

!!! warning "Traps in single-cell Python"
    - **Orientation:** Python is cells x genes, R/Bioconductor genes x cells.
    - **Views:** `adata[mask]` is a view of the original; add `.copy()` before you change it.
    - **Counts are overwritten:** after `normalize_total`/`log1p`, `.X` is no longer raw counts.
      Keep them in `layers["counts"]` first; scVI needs them.
    - **Units:** `pct_counts_mt` is a percentage (5 means 5 %), not a fraction.
    - **Labels are text:** Leiden clusters are `"0"`, `"1"`, ... (categories), not numbers.
    - **Thresholds belong to a dataset:** QC values from one chemistry or tissue can throw away
      good cells in another. Look at the violins of every batch.
    - **Converting to R loses parts:** check what arrived (`.uns` is often dropped).

## R, RStudio and Positron

| Command | What it does |
|---|---|
| `install.packages("<pkg>")` / `library(<pkg>)` | Install / load a package |
| `?<function>` | Help for a function |
| `getwd()` | Current working directory |
| `here::here("data", "<file>.csv")` | Path relative to the project root, works on every computer |
| `source("R/<file>.R")` | Load functions from a file |
| `testthat::test_dir("tests/testthat")` | Run the tests |
| `renv::init()` / `renv::snapshot()` / `renv::restore()` | Start / record / recreate the project's package versions |
| `sessionInfo()` | R and package versions, for methods sections and bug reports |

| RStudio shortcut | Windows / Linux | macOS |
|---|---|---|
| Run current line or selection | ++ctrl+enter++ | ++cmd+enter++ |
| Run the whole file | ++ctrl+shift+enter++ | ++cmd+shift+enter++ |
| Insert `<-` | ++alt+minus++ | ++option+minus++ |
| Insert pipe `%>%` (or `|>` with *Use native pipe operator* on in *Global Options* → *Code*) | ++ctrl+shift+m++ | ++cmd+shift+m++ |
| Clear the console | ++ctrl+l++ | ++ctrl+l++ |

Most RStudio shortcuts also work in Positron.

## Claude Code

!!! danger "Before you start the agent"
    `cd` into your project folder first, and commit. Never start Claude Code in your home folder or
    in a folder with sensitive data.

**In the terminal**

| Command | What it does |
|---|---|
| `claude` | Start a session in the current folder |
| `claude "<task>"` | Start a session with a first prompt |
| `claude -c` | Continue the most recent conversation in this folder |
| `claude -r` | Pick an earlier conversation to resume |
| `claude -p "<question>"` | Answer once and exit, without an interactive session |
| `claude --version` / `claude update` / `claude doctor` | Version / update / check the installation |

**Inside a session: type `/` to see all commands**

| Command | What it does |
|---|---|
| `/help` | Help and the list of commands |
| `/init` | Create a `CLAUDE.md` file describing your project for the agent |
| `/memory` | Edit `CLAUDE.md` instruction files |
| `/permissions` | Review and change what the agent may do without asking |
| `/sandbox` | Switch sandbox mode on or off (supported platforms only) |
| `/model` | Switch the model |
| `/context` | How full the conversation's context is |
| `/compact` | Summarise the conversation to free up context |
| `/clear` | Start a fresh conversation |
| `/rewind` | Go back to an earlier point, in the conversation and/or the code |
| `/resume` | Open an earlier conversation |
| `/mcp` | Manage MCP connections to external tools and data |
| `/plugin` | Install and manage plugins (e.g. Superpowers) |
| `/usage` | Plan usage and limits |
| `/status` | Version, model and account |
| `/login` / `/logout` | Sign in to / out of your account |
| `/exit` | Quit |

**Keys and prefixes**

| Key | What it does |
|---|---|
| ++esc++ | Stop Claude mid-answer so you can redirect it. The work so far is kept |
| ++esc++ ++esc++ | With an empty prompt: open the rewind menu |
| ++shift+tab++ | Cycle permission modes: *Manual* (asks before every edit) → *accept edits* → *plan* (only plans, changes nothing) |
| `@<file>` | Point Claude to a file (with autocomplete) |
| `!<command>` | Run a shell command yourself and show its output to Claude |
| ++ctrl+o++ | Show the detailed transcript: every tool call and command |
| ++ctrl+c++ | Interrupt; with an empty prompt, press twice to exit |
| ++shift+enter++ | New line in your prompt (works in most terminals) |

Full reference: [Claude Code commands](https://code.claude.com/docs/en/commands) ·
[keyboard shortcuts](https://code.claude.com/docs/en/interactive-mode).
