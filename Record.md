1. Reading literature
2. Compiling information
3. Meeting with researchers about the topic
4. Getting familiar with the topic
5. Meeting with genomic side about scRNA-seq techniques that cover the entire transcript. 
6. Gathering keywords that are related to our topic to search for relevant papers that have good quality databases from which we can start our analysis.
7. Dataset: https://registry.opendata.aws/tabula-muris-senis/ 
8. Writing the Research Training Report
9. Reading more papers
10. Finding out how to start processing the data
11. Starting with liver smartseq2 data, up until the clustering of gene count data by cell type. 

to retrieve the facs/smart seq 2 data from the publicly available tabula muris senis project:
- aws s3 ls --no-sign-request s3://czb-tabula-muris-senis/ - to access the files
- navigate to metadata and downloaded the file: tabula-muris-senis-facs-official-raw-obj__cell-metadata__cleaned_ids__read1_read2.csv
- filtered the metadata file for only the liver tissue data. there are viable and handpicked cells, but since every single 3months cell is handpicked we need to generate bam files for every single liver cell
- generate bam files since the data only has fastq files
- modules needed for the bam creation:

| Software        | Purpose                                | Version Notes                           |
| --------------- | -------------------------------------- | --------------------------------------- |
| **STAR**        | Splice-aware aligner (produces BAMs)   | ≥2.7 recommended for single-cell        |
| **AWS CLI**     | Stream FASTQs from S3                  | Version 2+ supports `--no-sign-request` |
| **samtools**    | Index BAMs, QC                         | Optional but highly recommended         |
| **bash**        | Supports process substitution `<(...)` | Standard on SLURM clusters              |
| **gzip / zcat** | Decompress gzipped FASTQs              | Usually pre-installed                   |

- the fastq files will be streamed since the data is too large to be wholly downloaded and the bam files will be generated and saved locally.

A Note for your BRIE2 Step:
When you eventually run BRIE2, it will ask for a reference file.
You should provide BRIE2 with a GTF file or a BRIE-pre-processed index.
Crucial: Use the exact same GTF file (gencode.vM25.annotation.gtf) that you used to build the STAR index. If the chromosome names or gene IDs don't match perfectly between the BAM and the BRIE reference, the analysis will fail.
# Alternative Splicing During Aging in Mouse Liver

## Project Overview

This project investigates **RNA splicing changes during aging** in mouse liver cells using **single-cell RNA sequencing data**.

The goal is to determine whether aging affects:

- How genes are expressed
- How genes are spliced
- Which protein isoforms are produced

Traditional gene expression analysis focuses on **how much RNA is produced** from each gene.  
However, this project focuses on **how RNA molecules are constructed**, specifically how exons are included or excluded during splicing.

This allows us to study:

> How aging affects the *quality of RNA transcripts*, not just their quantity.

---

## Biological Question: Splicing During Aging

Liver cells undergo functional changes during aging, including:

- Reduced metabolic efficiency
- Increased inflammation
- Decline in detoxification capacity

One possible cause of these changes is **altered RNA splicing**.

Cells may continue expressing the same genes but produce **different transcript isoforms**, leading to proteins with altered structure or function.

### Experimental Groups

Cells are divided into two groups:

**Group 0 – Young**

- 3-month-old mouse liver cells
- Represents healthy adult liver tissue

**Group 1 – Aging**

- Older mouse liver cells
- Represents aging liver tissue

### Main Research Question

We aim to answer the following question:

> Do aging liver cells produce different RNA isoforms compared to young liver cells?

Specifically:

- Are certain exons included more frequently in young cells?
- Are the same exons skipped more often in older cells?
- Do these changes occur even when gene expression remains constant?

This distinction is important because:

- A gene may show no expression change
- But its protein product may still change due to splicing differences

---

## Alternative Splicing and Isoforms

Genes consist of:

- Exons (coding regions)
- Introns (non-coding regions)

During RNA processing:

- Introns are removed
- Exons are joined together

However, exons are not always included in the same way.

This process is called **alternative splicing**.

Alternative splicing allows a single gene to produce multiple proteins.

These different RNA products are called:

**Isoforms**

Isoform changes can alter:

- Protein size
- Protein structure
- Enzymatic activity
- Cellular localization

---

## Skipped Exons (SE)

This project focuses on one specific splicing mechanism:

**Skipped Exons (SE)**

Skipped exons represent the most common type of alternative splicing.

Annotation files:

- SE.filtered.gtf.gz
- SE.lenient.gtf.gz

### Definition

A skipped exon event occurs when:

- One transcript includes an exon
- Another transcript excludes the same exon

Two possible isoforms exist:

**Inclusion Isoform**

- Exon is included
- Full-length protein produced

**Exclusion Isoform**

- Exon is skipped
- Shorter protein produced

---

## Example of a Skipped Exon Event

### Young Liver Cells

A metabolic gene includes Exon 5 in most transcripts.

Ψ ≈ 0.9

Meaning:

- 90% of transcripts include the exon
- Full-length protein is produced

---

### Aging Liver Cells

The same gene begins skipping Exon 5.

Ψ ≈ 0.2

Meaning:

- Only 20% of transcripts include the exon
- Most proteins lack this region

---

### Biological Consequence

The resulting protein may:

- Be shorter
- Have altered structure
- Function less efficiently

This could contribute to:

- Reduced metabolism
- Toxin accumulation
- Liver dysfunction

---


This ensures coordinate compatibility with TMS.

---

## 4. STAR Alignment

Each Smart-seq2 cell was aligned independently using STAR.

Key parameters:

- `--twopassMode Basic`
- `--outSAMtype BAM SortedByCoordinate`
- Splice-aware alignment enabled
- Multimappers filtered

Output per cell:

- `Aligned.sortedByCoord.out.bam`
- `SJ.out.tab`
- `Log.final.out`

BAM files stored at:
/ifs/igc/folders/RRA/lucasfaria/project/bam_files


These BAMs are:

- Coordinate sorted
- Splice-aware
- Suitable for splicing quantification

---

## 5. Inputs Prepared for BRIE2

BRIE2 requires:

1. BAM files
2. Gene annotation (GTF)
3. Optional event definitions
4. Cell-level covariates

From our pipeline:

- BAMs → generated via STAR
- GTF → GENCODE M25
- Metadata → filtered liver Smart-seq2 table

We now have:

Aligned transcriptomic reads + gene annotation + cell metadata  
→ Ready for BRIE2 probabilistic splicing modeling.

---

## Current Status

Raw FASTQs  
→ Genome-aligned splice-aware BAMs  
→ BRIE2-ready inputs

Next step: BRIE2 isoform quantification and differential splicing modeling.

## Measuring Splicing with BRIE2

Splicing is quantified using BRIE2.

BRIE2 estimates exon inclusion levels using a metric called:

**Ψ (Psi) – Percent Spliced In**

### Definition of Psi

Ψ represents the fraction of transcripts that include a specific exon.

Interpretation:

| Psi Value | Interpretation |
|---------|----------------|
| Ψ ≈ 1 | Exon almost always included |
| Ψ ≈ 0.5 | Mixed inclusion |
| Ψ ≈ 0 | Exon mostly skipped |

Psi allows direct comparison between:

- Young cells
- Aging cells

---

## Single-Cell Resolution

This project uses **single-cell RNA sequencing**.

Advantages:

- Each cell is analyzed individually
- Cellular heterogeneity can be detected
- Rare splicing events can be identified

This allows us to observe:

- Cell-to-cell variability
- Aging-specific splicing patterns
- Isoform switching

---

## BRIE2 Annotation Files

### Skipped Exon Annotation Files

Files:

- SE.filtered.gtf.gz
- SE.lenient.gtf.gz

These files contain:

- Exon coordinates
- Gene identifiers
- Splicing event definitions

They define:

- Which exons can be skipped
- Where they are located
- Which transcripts they belong to

---

## BRIE2 Feature Files

Files:

- mouse_features.filtered.csv.gz
- mouse_features.lenient.csv.gz

These files describe biological properties of each exon.

Features include:

- Splice site strength
- Sequence characteristics
- Exon length
- Flanking intron properties

---

## Bayesian Modeling in BRIE2

Single-cell RNA sequencing often produces sparse data.

Many cells have:

- Few reads
- Incomplete transcript coverage

BRIE2 addresses this using a Bayesian approach.

When data is limited:

- BRIE2 uses exon features
- Estimates likely splicing behavior
- Generates informed predictions

Example:

If an exon has:

- Weak splice sites

BRIE2 assumes:

- Exon likely skipped

Unless sequencing data suggests otherwise.

This prior knowledge improves accuracy.

---

## Genome Reference

### Genome Assembly

Mouse genome assembly:

GRCm38

Also known as:

mm10

This is the standard mouse reference genome.

---

### Gene Annotation

Gene annotation version:

GENCODE vM25

Defines:

- Gene locations
- Exon boundaries
- Transcript structures

---

## Alignment Consistency

All datasets use the same genome assembly.

STAR alignment:

- Built on GRCm38

BRIE2 annotations:

- Built on GRCm38

Because the genome versions match:

- Coordinates align perfectly
- No conversion required
- No mapping inconsistencies

Example coordinate:

Chromosome 1: 4,500,000–4,500,200

This region refers to the exact same DNA in:

- STAR alignments
- BRIE2 annotations

---

## Summary

This project analyzes:

- Alternative splicing
- Skipped exon events
- Aging-related isoform changes

In:

- Mouse liver cells
- Single-cell resolution

Tools used:

- STAR for alignment
- BRIE2 for splicing analysis

Genome reference:

- GRCm38 / mm10

Goal:

Determine whether aging alters the **structure of RNA transcripts** and therefore changes the proteins produced by liver cells.

