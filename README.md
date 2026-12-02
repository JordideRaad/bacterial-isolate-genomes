# Bacterial Isolate Genomes

A small, reproducible workflow that takes Oxford Nanopore reads of bacterial isolates from raw reads to quality-checked, annotated genomes, and records the result for every strain in one metadata table: a genome database in miniature.

> **Status: in development.** This README is the project plan. Sections are marked as they are completed.

All data used in this project are public sequencing reads from the European Nucleotide Archive (ENA). No confidential or unpublished data are used.

---

## Why this project

Microbial genome collections are only useful when every genome is consistent, complete and traceable: which reads it came from, which tools and versions produced it, and how good it is. This project builds that discipline into a workflow:

- each isolate goes through the same, version-pinned steps;
- quality is measured, not assumed (completeness, contamination, contiguity);
- every strain ends up as one row in a metadata table, with the tool versions and run date that produced it.

It also serves as hands-on practice with prokaryotic genome tools and with workflow management, building on earlier experience with eukaryotic genome assembly and annotation.

---

## Scope

**In scope**

- 3 isolates of one bacterial species, Oxford Nanopore reads only
- read QC, filtering, assembly, polishing, assembly QC and annotation
- a metadata table with one row per strain
- a Snakemake workflow that runs the whole process from a sample sheet

**Deliberately out of scope**

| Left out | Reason |
|---|---|
| Basecalling (Dorado) | Requires raw signal data (POD5) and preferably a GPU. The project starts from basecalled FASTQ files; Dorado is the upstream step in a real pipeline. |
| Taxonomic classification (GTDB-Tk) | Its reference database is too large for a laptop. The species is known from the ENA metadata. |
| Hybrid assembly with short reads | Keeps the project focused on long-read workflows. |

---

## Data

Source: [ENA](https://www.ebi.ac.uk/ena/browser/home). Selection criteria:

- one species, preferably industrially relevant (e.g. *Lactiplantibacillus plantarum* or *Bacillus subtilis*)
- instrument platform: Oxford Nanopore; library strategy: WGS; source: isolate (not metagenome)
- preferably recent chemistry (R10.4.1)
- at least ~50× coverage (≥ ~250 Mb of reads for a ~5 Mb genome)

The chosen isolates are listed in `config/samples.tsv`, with the reason for each choice in `docs/decisions.md`.

| strain_id | ENA run accession | species | chemistry | reads (Mb) |
|---|---|---|---|---|
| *to be filled in* | | | | |

---

## Workflow

| Step | Tool | Purpose |
|---|---|---|
| 1. Read QC | NanoPlot or seqkit | Know the input before trusting it: read length, quality, total yield |
| 2. Filtering and subsampling | Filtlong | Keep the best reads, subsample to ~100× to control runtime |
| 3. Assembly | Flye | De novo long-read assembly |
| 4. Polishing | Medaka | Consensus correction; the model must match the sequencing chemistry |
| 5. Assembly QC | QUAST, CheckM2 | Contiguity (contigs, N50) and completeness/contamination |
| 6. Annotation | Bakta (light database) | Prokaryotic gene annotation |
| 7. Metadata table | `scripts/collect_metrics.py` | One row per strain, with tool versions and run date |
| *8. Optional* | Panaroo | Pangenome comparison of the strains (comparative genomics) |

### Metadata table

`results/genome_metadata.csv`, one row per strain:

| Column | Source |
|---|---|
| `strain_id`, `accession`, `species`, `chemistry` | `config/samples.tsv` |
| `read_n50`, `coverage` | read QC |
| `assembly_length`, `n_contigs`, `n_circular` | Flye, QUAST |
| `completeness`, `contamination` | CheckM2 |
| `n_genes` | Bakta |
| `flye_version`, `medaka_version`, `bakta_version` | tool output |
| `run_date` | workflow |

Recording tool versions and the run date with every genome makes it possible to tell later which results were produced by which version of the workflow.

---

## Project structure

```text
bacterial-isolate-genomes/
├── config/
│   ├── samples.tsv          # strain_id, accession, chemistry
│   └── config.yaml          # parameters (coverage target, Medaka model, threads)
├── workflow/
│   ├── Snakefile
│   └── envs/                # one conda environment per tool, versions pinned
├── scripts/
│   └── collect_metrics.py   # builds results/genome_metadata.csv
├── docs/
│   └── decisions.md         # design decisions and their reasons
├── data/                    # downloaded reads (not in Git)
├── results/                 # workflow output (not in Git, except the metadata table)
└── README.md
```

---

## Plan

| Phase | Content | Learning goal | Status |
|---|---|---|---|
| 0. Setup | WSL2 (Ubuntu), Miniforge/mamba with the Bioconda channel; choose the species and 3 isolates; download reads for 1 isolate | A working Linux environment on Windows | to do |
| 1. Manual run, 1 isolate | Run every step by hand in Bash and inspect each output | Understand each tool before automating it | to do |
| 2. Python | `collect_metrics.py` parses QUAST, CheckM2 and Bakta output into the metadata table | Python on real tool output | to do |
| 3. Snakemake | Turn the steps into rules; run all 3 isolates from `samples.tsv` | Workflow management | to do |
| 4. Documentation | README results, `docs/decisions.md`, interpretation of the metadata table | Clear, reproducible presentation | to do |
| 5. Optional | Panaroo pangenome comparison | Comparative genomics | optional |

---

## Requirements

- Linux or WSL2 on Windows
- [Miniforge](https://github.com/conda-forge/miniforge) (conda/mamba) with the `conda-forge` and `bioconda` channels
- ~16 GB RAM; a few GB of disk space per isolate, plus the Bakta (light) and CheckM2 databases

Exact tool versions are pinned in `workflow/envs/` once the environments are set up.

## How to run

*To be added when the workflow is complete.*

## Results

*To be added: the metadata table and a short interpretation.*

## Limitations

*To be added.* Known in advance: the results depend on the quality and chemistry of the public reads; no basecalling or taxonomic classification is performed.
