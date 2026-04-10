# 1. Project Plan

## Introduction
The aim of this project is to practice some common bioinformatic methods, such as genome assembly and gene expression analysis. This will be performed by reproducing key parts of the study by Zhou et al. (2023) on Niphotrichum japonicum. Niphotrichum japonicum is a highly stress tolerant moss that is capable of surviving both heat and drought which makes it a good alternative when studying resilience. The original study generated a chromosome-level genome assembly using Illumina short reads, Nanopore long reads, and Hi-C data, and investigated transcriptomic responses under heat stress. In this project, a similar approach with Illumina, nanopore, Hi-C and RNA-seq will be applied. 


## Data and samples
In this project a genome assemply will be performed, followed by polishing, scaffolding and differential expression.
### Table 1. Overview of type of data and techniques
| Data type | Read type | Used in |
|----------|----------|--------|
| DNA | Nanopore (long reads) | Genome assembly |
| DNA | Illumina (short reads) | Polishing |
| Hi-C | Illumina (short reads) | Scaffolding |
| RNA-seq | Illumina (short reads) | Differential expression |


## Workflow

The project follows a bioinformatic pipeline from raw data to biological interpretation. Some of the analyses are expected to take a long time to run so time managment will be crucial to be able to meet all deadlines. 

### Table 2. Overview of pipeline

| Step | Description | Software |
|------|------------|----------|
| 1. Pre-processing | Quality control and trimming | FastQC, Trimmomatic |
| 2. Genome assembly | Assembly of long reads | Canu |
| 3. Polishing | Error correction | Pilon |
| 4. Assembly evaluation | Quality assessment | BUSCO, QUAST |
| 5. Annotation | Gene prediction and functional annotation | BRAKER2, eggNOG | 
| 6. Expression analysis | RNA-seq analysis | STAR, featureCounts, DESeq2 | 



### Data Managment
The project will run on UPPMAX, where there is a limit on the storage. I will therefore try to keep it to a minimum and be careful with the use of storage. All documentation and code will be stored in a GitHub repository. The directory will be divided into three folders, data, analyses and code. 

## Timeframe

### Table 2. Timeline

| Date | Step |
|------|------|
| 10/4 | Project plan |
| 16/4 | Genome assembly |
| 28/4 | Annotation |
| 11/5 | RNA mapping |
| 19/5 | Differential expression |
| 22/5 | Wiki completed |
| 26/5 | Presentation |


