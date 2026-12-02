# Bacterial Isolate Genomes

A small, reproducible workflow that takes Oxford Nanopore reads of bacterial isolates from raw reads to quality-checked, annotated genomes, and records the result for every strain in one metadata table: a genome database in miniature.

> **Status: in development.** This README is the project plan. Sections are marked as they are completed.

All data used in this project are public sequencing reads from the European Nucleotide Archive (ENA). No confidential or unpublished data are used.

---

## Why this project

Microbial genome collections are only useful when every genome is consistent, complete and traceable: which reads it came from, which tools and versions produced it, and how good it is. This project builds that discipline into a workflow:

- each isolate goes through the same, version-pinned steps;
- quality is measured, not assumed (completeness, contamination, contiguity);
- every assembly gets a versioned identifier and a checksum, so a re-run adds a new version instead of overwriting the old one;
- metadata from the sequencing archive is harmonized against a controlled vocabulary before it enters the table;
- each genome passes or fails explicit QC rules, and the reason is recorded.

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
| 7. Metadata harmonization | `scripts/harmonize_metadata.py` | Fetch sample metadata from ENA and map it to a controlled vocabulary |
| 8. QC gate | `scripts/collect_metrics.py` | Apply the QC rules below; record `qc_status` and `qc_reason` |
| 9. Metadata table | `scripts/collect_metrics.py` | One row per assembly version, with checksum, tool versions and run date |
| *10. Optional* | Panaroo | Pangenome comparison of the strains (comparative genomics) |

### Metadata table

`results/genome_metadata.csv`, one row per **assembly version** (append-only):

| Column | Source |
|---|---|
| `assembly_id`, `assembly_version` | workflow (`<strain_id>_v<n>`) |
| `fasta_md5` | checksum of the final assembly FASTA |
| `strain_id`, `accession`, `species`, `chemistry` | `config/samples.tsv` |
| `strain_name`, `isolation_source`, `country`, `collection_date` | ENA sample metadata, harmonized |
| `read_n50`, `coverage` | read QC |
| `assembly_length`, `n_contigs`, `n_circular` | Flye, QUAST |
| `completeness`, `contamination` | CheckM2 |
| `n_genes` | Bakta |
| `qc_status`, `qc_reason` | QC rules |
| `flye_version`, `medaka_version`, `bakta_version`, `checkm2_version` | tool output |
| `workflow_commit` | Git commit hash of this repository at run time |
| `run_date` | workflow |

### Versioning

The metadata table is append-only. When a genome is reprocessed (for example with a new Bakta database or a different Medaka model), it gets a new `assembly_version` and a new row; earlier rows are kept. Together with the checksum, the tool versions and the workflow commit, this makes it possible to tell exactly which result came from which version of the data and the workflow, and to detect whether a re-run actually changed the assembly.

### Metadata harmonization

Sample metadata in public archives is entered by many different submitters and is often inconsistent: strain names written in different ways, free-text countries, missing or partial dates. `scripts/harmonize_metadata.py` fetches the ENA sample records for each isolate and:

- maps free-text values to a small controlled vocabulary (e.g. country names to ISO 3166 codes);
- normalizes dates to ISO 8601 and keeps partial dates (year only) as partial, rather than inventing a day;
- records missing values explicitly as missing, and logs every value it changed.

### QC rules

Initial thresholds, set in `config/config.yaml` and justified in `docs/decisions.md`:

| Metric | Pass | Source |
|---|---|---|
| Completeness | ≥ 95 % | CheckM2 |
| Contamination | ≤ 5 % | CheckM2 |
| Number of contigs | ≤ 10 | QUAST |
| Read coverage | ≥ 50× | read QC |

A genome that fails any rule gets `qc_status = fail` and the failed rule(s) in `qc_reason`. Failed genomes stay in the table: a recorded failure is information, a silently dropped genome is not.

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
│   ├── harmonize_metadata.py # fetches and harmonizes ENA sample metadata
│   └── collect_metrics.py   # applies QC rules, builds results/genome_metadata.csv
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
| 0. Setup | WSL2 (Ubuntu), Miniforge/mamba with the Bioconda channel, pinned environments; choose the species and 3 isolates; download reads for 1 isolate | A working Linux environment on Windows | in progress |
| 1. Manual run, 1 isolate | Run every step by hand in Bash and inspect each output | Understand each tool before automating it | to do |
| 2. Python | `harmonize_metadata.py` and `collect_metrics.py`: harmonized metadata, QC rules, versioned metadata table | Python on real tool output and messy metadata | to do |
| 3. Snakemake | Turn the steps into rules; run all 3 isolates from `samples.tsv` | Workflow management | to do |
| 4. Documentation | README results, `docs/decisions.md`, interpretation of the metadata table | Clear, reproducible presentation | to do |
| 5. Optional | Panaroo pangenome comparison | Comparative genomics | optional |

---

## Requirements

- Linux or WSL2 on Windows
- [Miniforge](https://github.com/conda-forge/miniforge) (conda/mamba) with the `conda-forge` and `bioconda` channels
- ~16 GB RAM (developed on a 16 GB laptop with WSL2); a few GB of disk space per isolate, plus the Bakta (light) and CheckM2 databases, stored outside the repository

Exact tool versions are pinned in `workflow/envs/` once the environments are set up.

## How to run

*To be added when the workflow is complete.*

## Results

*To be added: the metadata table and a short interpretation.*

## Limitations

*To be added.* Known in advance: the results depend on the quality and chemistry of the public reads; no basecalling or taxonomic classification is performed.
