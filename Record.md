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

The Biological Question: "Splicing during Aging"

In your metadata, you are splitting cells into two groups:

Group 0: 3-month-old liver cells (Young).
Group 1: Older liver cells (Aging).

You are asking: "Are there specific genes that produce different protein versions (isoforms) in old liver cells compared to young ones?"

Even if a gene’s overall expression stays the same, the cell might start "skipping" certain parts of the gene (exons) as it ages. This can change how the resulting protein functions, potentially contributing to liver decline, metabolic changes, or inflammation.

2. The Specific Mechanism: "Skipped Exons" (SE)

Your annotation file is named SE.filtered.gtf.gz.

SE stands for Skipped Exon. This is the most common type of alternative splicing.

In one cell, a gene might include an exon (Inclusion).

In another cell, that same gene might "skip" that exon (Exclusion).

BRIE2 measures the ratio of these two versions, called Ψ(Psi - Percent Spliced In).

In 3-month-old liver cells, a metabolic gene always includes Exon 5 (Ψ≈0.9).

In 18-month-old liver cells, the same gene starts skipping Exon 5 (Ψ≈0.2).

Result: The older liver is now making a shorter version of that metabolic protein, which might be less efficient at processing toxins.

In summary: You are mapping the landscape of RNA splicing changes in the aging liver at single-cell resolution. This allows you to see if aging affects the quality of the transcripts (splicing) rather than just the quantity (gene expression).

-The "Mouse Features" Files
mouse_features.filtered.csv.gz
mouse_features.lenient.csv.gz

-SE (Skipped Exon) Files
SE.filtered.gtf.gz
SE.lenient.gtf.gz

How BRIE2 uses them: When a single cell has very few reads, BRIE2 looks at these features to make a "smart guess." For example, if an exon has very weak splice sites, BRIE2's Bayesian model starts with a "prior" assumption that the exon is likely to be skipped unless the sequencing data proves otherwise.

Genome Assembly: GRCm38 (which is the Ensembl name for mm10).
Annotation Version: GENCODE vM25.
This confirms you are working with the Mouse genome on the most widely used stable assembly (mm10).

Since your STAR index was built with GRCm38 and your BRIE2 annotations (vM17) are also for GRCm38, the physical coordinates (e.g., chromosome 1, position 4,500,000 to 4,500,200) point to the exact same piece of DNA.

