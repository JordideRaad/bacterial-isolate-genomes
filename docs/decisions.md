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

## 2026-12-02 · LP8 and GA_C_14 dropped: no raw reads deposited
**Decision:** Remove LP8 and GA_C_14 from the isolate selection. Choose two replacement isolates from `docs/selection/lplantarum_ont_runs.tsv`.
**Reason:** ENA and NCBI SRA have no read runs for either strain, whether searched by BioProject (PRJNA1196694, PRJNA1037459) or by BioSample (SAMN45628971, SAMN38172807). Only the finished assemblies were deposited (GCA_046244405, GCA_033802745). The workflow starts from raw reads, so it cannot process these strains. The same check confirmed that the GA_C_14 BioSample printed in its paper (SAMN338172807) is a typo for SAMN38172807, the BioSample linked to its assembly.
**Alternatives considered:** Keeping both as rows without reads, so the record stays visible; asking the authors for the reads.

## 2026-12-02 · Contents of config/samples.tsv
**Decision:** `config/samples.tsv` holds only what is known before the workflow runs: identifiers, expected species and genome size, sequencing chemistry, basecaller, the reference assembly and the source paper. Measured values go into `results/genome_metadata.csv`. Archive metadata (country, isolation source, dates) is fetched from ENA by the harmonization step.
**Reason:** Inputs, fetched metadata and results each have their own source and their own file, so every value has one place where it is defined.
**Alternatives considered:** One sample sheet that also holds ENA metadata and QC results.

## 2026-12-02 · Strain identifiers of the form LPLA_nnn
**Decision:** Give each isolate its own `strain_id` (`LPLA_001`, `LPLA_002`, …) and keep the published name in a separate `strain_name` column.
**Reason:** Published strain names are written inconsistently (Lp900, LP8, GA_C_14), and different submitters can use the same name for different strains. A project-assigned ID is unique, safe to use in file names, and never changes.
**Alternatives considered:** Using the published strain names directly as IDs.

## 2026-12-02 · Missing values: "unknown" vs "NA"
**Decision:** In `config/samples.tsv`, `unknown` means the value exists but the source does not state it (for example the basecalling model). `NA` means the field does not apply. Cells are never left empty.
**Reason:** An empty cell cannot be told apart from a value that was forgotten. The two codes separate "we looked and it isn't reported" from "this doesn't apply". An `unknown` basecalling model, for example, means the closest Medaka model has to be chosen or the model read from the FASTQ headers.
**Alternatives considered:** Empty cells; a single `NA` for every missing value.

## 2026-12-02 · Genome size taken from the reference assembly
**Decision:** Set `genome_size` to the total length of each isolate's reference assembly, chromosome plus plasmids (Lp900: 3,366,401 bp, GCA_016894405.1).
**Reason:** Filtlong uses the genome size to subsample to the target coverage. *L. plantarum* genome size varies by several hundred kb between strains, mostly through plasmids, so a per-strain value gives a more accurate coverage target than one value for the species.
**Alternatives considered:** One fixed species value (about 3.3 Mb) for all isolates.

## 2026-12-02 · Lpl15 added as LPLA_002
**Decision:** Add *L. plantarum* Lpl15 (López-García et al. 2026, doi:10.3389/fbinf.2026.1936258) as `LPLA_002`, with Nanopore run ERR17033321 and reference assembly GCA_982566385.1.
**Reason:** Unlike LP8 and GA_C_14, its raw Nanopore reads are public in ENA (229,823 reads, 1.17 Gb, about 340× coverage). The ENA read and base counts match the raw figures in the paper. The paper's 0.6 Gb and 175× are after its own filtering. The reference is a hybrid Unicycler assembly (Illumina plus Nanopore) of 3,405,362 bp: a chromosome of 3,274,892 bp and three plasmids of 69,974, 57,072 and 3,424 bp. The 3.4 kb plasmid tests whether read filtering loses small plasmids.
**Alternatives considered:** The paper's other two strains, B282 and LPT703, which have Illumina reads only.

## 2026-12-02 · P. aeruginosa Y010 not included
**Decision:** Leave *Pseudomonas aeruginosa* Y010 (Wen et al. 2024, PRJNA1116115) out of `config/samples.tsv`.
**Reason:** The project is a collection of *L. plantarum* genomes. A strain of another species would not fit the species-level checks or the comparison between strains.
**Alternatives considered:** Including it as an outgroup or as an extra test case for the workflow.

## 2026-12-02 · Lpl15 linked to the BioSample of its Nanopore run
**Decision:** Use SAMEA122177661, the BioSample of the Nanopore run, as the `biosample` of LPLA_002.
**Reason:** ENA has two BioSamples for Lpl15. The Nanopore run is linked to SAMEA122177661, while the Illumina run and the assembly are linked to SAMEA122177660. Both samples carry the same taxon, country and isolation source. The workflow starts from the Nanopore reads, so the sample those reads belong to is the right link.
**Alternatives considered:** SAMEA122177660, the sample linked to the reference assembly.

Other problems found in the ENA records of PRJEB111681, kept as test material for metadata harmonization:
- The assemblies of B282 and LPT703 are linked to each other's samples: the assembly named "LPT7031" points to the B282 sample, and the assembly named "B282" points to the LPT70-3 sample.
- The strain name LPT703 is written three ways: LPT703 (paper), LPT70-3 (ENA sample) and LPT7031 (assembly name).
- The `strain` field is empty on the Lpl15 samples. The name appears only in the sample alias and title.
- All four runs have library strategy `WGA` (whole-genome amplification), while the paper describes ordinary whole-genome sequencing (`WGS`).
- GCA_982566385 is filed as `contig` level with no chromosome or plasmids assigned, while the paper reports a complete, circularized genome.

## 2026-12-03 · Basecalling recorded in four columns
**Decision:** Record basecalling in `config/samples.tsv` as four columns: `basecaller`, `basecaller_version`, `basecall_mode` (fast, hac or sup) and `basecall_model` (the full model string, e.g. `dna_r10.4.1_e8.2_400bps_hac@v4.3.0`).
**Reason:** Sources report these separately and often only in part: the Lp900 paper names the basecaller and its version but not the mode, and the Lpl15 FASTQ headers give the model but not the Dorado version. Separate columns let each known part be recorded and each unknown part be marked `unknown`. The model string is what Medaka needs to choose its polishing model.
**Alternatives considered:** One free-text basecaller column.

## 2026-12-03 · FASTQ headers take precedence over the paper
**Decision:** Where the FASTQ headers and the paper disagree about basecalling, record the value from the headers. For Lpl15 this is `hac`, while the paper says the super-accurate (SUP) model was used.
**Reason:** The headers are written by the basecaller itself when the reads are produced. The paper is written afterwards and can be wrong or describe a different run. The headers of ERR17033321 state `basecall_model_version_id=dna_r10.4.1_e8.2_400bps_hac@v4.3.0`.
**Alternatives considered:** Following the paper; recording the mode as `unknown` because the two sources conflict.

## 2026-12-03 · Medaka model for LPLA_002
**Decision:** Polish LPLA_002 with the Medaka model `r1041_e82_400bps_hac_v4.3.0`.
**Reason:** It matches the basecalling model in the FASTQ headers exactly, and it is included in the pinned Medaka 2.3.0.
**Alternatives considered:** None needed, because an exact match exists.

## 2026-12-03 · Medaka model for LPLA_001: closest R9.4.1 model, r941_min_fast_g507
**Decision:** Polish LPLA_001 (Lp900) with the Medaka model `r941_min_fast_g507`.
**Reason:** Lp900 was basecalled with Guppy 2.0.10, which is older than every R9.4.1 model in the pinned Medaka 2.3.0, so no exact match exists. Of the available models, `r941_min_*_g507` is the closest: it is for the MinION (Lp900 was sequenced on a MinION Mk1), for the R9.4.1 flow cell with the E8 motor protein used by SQK-LSK109, and for the oldest Guppy version Medaka still supports (5.0.7). The mode is not stated in the paper, and Guppy 2.x predates the fast/hac/sup modes. Its reads are less accurate than those of any Guppy 5 model, so their error profile is closest to the `fast` model.
**Alternatives considered:** `r941_min_hac_g507`; `r941_e81_*_g514` (for the E8.1 motor protein of Kit 12, not SQK-LSK109); `r941_prom_*_g507` (PromethION). Because Lp900 has a hybrid reference assembly, the fast and hac models can be compared on it directly, and this decision revisited if hac comes out closer.
