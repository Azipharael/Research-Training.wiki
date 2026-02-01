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