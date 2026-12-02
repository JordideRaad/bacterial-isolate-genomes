# Design decisions

## 2026-12-02 · Ubuntu 24.04 LTS for WSL2
**Decision:** Run the workflow on Ubuntu 24.04 LTS under WSL2.
**Reason:** 24.04 is a mature LTS release that Bioconda packages and their dependencies are widely built and tested against. 26.04 is recent, and tool support for it may still lag.
**Alternatives considered:** Ubuntu 26.04 LTS.

## 2026-12-02 · Miniforge as the conda distribution
**Decision:** Install conda/mamba through Miniforge, with the `conda-forge` and `bioconda` channels.
**Reason:** Miniforge uses `conda-forge` as its default channel, which is what Bioconda expects, and it ships with mamba for faster solving. It is small and avoids the licensing terms that apply to Anaconda's `defaults` channel.
**Alternatives considered:** Anaconda (large install, `defaults` channel), Miniconda.

## 2026-12-02 · One conda environment per stage
**Decision:** Give each tool its own pinned environment in `workflow/envs/` (readqc, flye, medaka, quast, checkm2, bakta, snakemake).
**Reason:** Bioinformatics tools often need conflicting versions of the same dependencies. Small environments solve faster, a tool can be updated without affecting the others, and Snakemake can attach an environment to each rule.
**Alternatives considered:** One large environment holding every tool.

## 2026-12-02 · Bakta pinned to 1.12.2, with the light database v6.0
**Decision:** Pin Bakta to 1.12.2 in `workflow/envs/bakta.yaml` and annotate with the Bakta light database v6.0 (2025-02-24, DOI 10.5281/zenodo.14916843).
**Reason:** The environment was first pinned to Bakta 1.5.1. The current light database (v6.0) requires Bakta 1.11 or newer, so 1.5.1 could not use it. The pin was raised to 1.12.2 to match the current database. The light database is used because the full database is too large for a laptop.
**Alternatives considered:** Keeping 1.5.1 with an older, compatible database; the full Bakta database.

## 2026-12-02 · Reference databases stored outside the repository
**Decision:** Keep reference databases outside the repository (currently `~/databases/`, for example `~/databases/bakta/db-light`), and point the workflow at them through configuration.
**Reason:** The databases are several GB, are downloaded rather than written by us, and do not belong in git. Keeping them outside the repository keeps it small and lets several projects share them.
**Alternatives considered:** A `databases/` folder inside the repository, excluded with `.gitignore`.

## 2026-12-02 · WSL2 memory limit set to 12 GB
**Decision:** Set `memory=12GB` (with `swap=8GB`) in `.wslconfig` on the 16 GB development laptop.
**Reason:** Assembly and annotation need more memory than the WSL2 default allows. 12 GB gives the Linux side enough memory and leaves about 4 GB for Windows.
**Alternatives considered:** The WSL2 default (half of the host RAM, 8 GB); a higher limit, which would leave Windows too little memory.
