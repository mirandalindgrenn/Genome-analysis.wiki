# 1. Project Plan

## Introduction
The aim of this project is to practice common bioinformatic methods such as genome assembly and gene expression analysis. This will be done by reproducing key parts of the study by Zhou et al. (2023) on Niphotrichum japonicum. Niphotrichum japonicum is a highly stress tolerant moss capable of surviving both heat and drought, making it a suitable model for studying resilience mechanisms.

The original study generated a chromosome-level genome assembly using Illumina short reads, Nanopore long reads, and Hi-C data, and investigated transcriptomic responses under heat stress. In this project, genome assembly and RNA-seq analysis will be performed using Nanopore, Illumina and RNA-seq data.

The aim is also to answer a biological question: Which genes are differentially expressed under heat stress in N. japonicum, and how can these be linked to stress response mechanisms? The results from the differential expression analysis will therefore be interpreted in relation to known stress-response mechanisms, such as heat shock proteins and stress-related pathways.


## Data and samples
In this project a genome assembly will be performed, followed by polishing, repeat masking, annotation and differential expression analysis.

### Table 1. Overview of type of data and techniques
| Data type | Read type | Used in |
|----------|----------|--------|
| DNA | Nanopore (long reads) | Genome assembly |
| DNA | Illumina (short reads) | Polishing |
| RNA-seq | Illumina (short reads) | Differential expression |


## Workflow

The project follows a bioinformatic pipeline from raw data to biological interpretation. Some of the analyses are expected to take a long time to run so time management will be crucial to be able to meet all deadlines.

### Table 2. Overview of pipeline

| Step | Description | Software |
|------|------------|----------|
| 1. Pre-processing | Quality control and trimming (before and after) | FastQC, Trimmomatic |
| 2. Genome assembly | Assembly of long reads | Flye |
| 3. Polishing | Error correction using short reads | Pilon |
| 4. Assembly evaluation | Quality assessment | BUSCO, QUAST |
| 5. Repeat masking | Masking repetitive elements before annotation | RepeatMasker |
| 6. Annotation | Gene prediction and functional annotation | BRAKER3, eggNOG, HISAT2 |
| 7. Expression analysis | RNA-seq mapping, read counting and DE analysis |  featureCounts, DESeq2 |

![Pipeline overview](https://github.com/mirandalindgrenn/Genome-analysis/blob/main/figures/pipeline.png?raw=true)
**Figure 1.** Pipeline overview

### Data Management
The project will run on UPPMAX, where there is a limit on the storage. I will therefore try to keep it to a minimum and be careful with the use of storage. Symbolic links will be used instead of copying raw data, large files will be compressed, and unnecessary intermediate files will be removed.

All code will be stored in a GitHub repository. The directory will be divided into three folders: data, analyses and code. A .gitignore will be created to ensure that unwanted files will not be pushed from UPPMAX to GitHub. 


## Timeframe

### Table 3. Timeline

| Date | Step |
|------|------|
| 10/4 | Project plan |
| 15–16/4 | Genome assembly |
| 21/4 | Polishing |
| 24/4 | Repeat masking |
| 28/4 | Annotation |
| 11/5 | RNA mapping |
| 13/5 | Read counting |
| 19/5 | Differential expression |
| 22/5 | Wiki completed |
| 26/5 | Presentation |