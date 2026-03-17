# Downloading the FASTQ files:

The script uses the wget utility to download hundreds (or thousands) of files from a remote server (in this case, the Tabula Muris Senis S3 bucket via HTTP) and saves them directly to your lab's high-performance storage.

It reads a text file (liver_facs_metadata_all_timepoints_fastq_urls.txt) containing a list of web addresses.

# Creating the reference genome:

It creates the "genomic map" (STAR Index) that the alignment software needs to quickly and accurately figure out where your liver RNA-seq reads originated from in the mouse genome.

- It downloads the specific "blueprints" for the mouse—the FASTA file (raw DNA sequence) and the GTF file (the list of where genes and exons are located) from the Gencode M25 release (GRCm38/mm10).

- It runs the STAR aligner in genomeGenerate mode. This process transforms the massive DNA text files into a searchable binary database. Once this index is built, you can align thousands of cells in the next step without having to read the whole genome every time.

### Parameters:

* --sjdbOverhang 99:

Reason: This is a critical parameter for splicing. The rule of thumb is (Read Length - 1). Since most standard Illumina sequencing (including your liver FACS data) is 100bp, an overhang of 99 is the "Gold Standard" for optimal detection of splice junctions.

# Aligning our FASTQ files and creating the BAM files: 

It is responsible for the massive task of converting thousands of raw FASTQ files into high-quality, sorted, and indexed BAM files that BRIE2 can understand.

The script processes a massive list of single cells in parallel batches using SLURM "Job Arrays." For every cell, it:

- Extracts Metadata: Looks at a specific line in your fastq_pairs.csv to find the sample name and its corresponding R1 and R2 sequence files.
- Aligns to Genome: Uses the STAR aligner to map the 100bp reads to the mouse genome index you built previously.
- Sorts & Cleans: Simultaneously converts the output to binary (BAM) format and sorts it by genomic coordinates.
- Indexes: Runs samtools index to create a .bai file for every cell, which is essentially a "table of contents" that allows BRIE2 to jump to specific genes instantly.

### Parameters:

* --outSAMattributes NH HI AS nM XS MD jM jI:

Reason: These are "Extra Info" tags added to every read. XS and MD are particularly important for BRIE2; they tell the tool about the strand of the RNA and specific mismatches, which helps distinguish between real splicing and sequencing errors.

* --twopassMode Basic:

Reason: Crucial for splicing. In the first pass, STAR finds all splice junctions. In the second pass, it uses those junctions to re-align "difficult" reads. This significantly increases the accuracy of your PSI (splicing ratio) calculations.

* --alignSJoverhangMin 8:

Reason: This forces STAR to ensure a read overlaps a junction by at least 8 bases before "believing" it is a real splice site. This reduces "false positive" splicing results caused by random alignments.

* samtools index:

Reason: Mandatory for BRIE2. BRIE2 does not read the whole BAM file; it "queries" specific coordinates. Without this index file (.bai), BRIE2 will fail immediately.

# BRIE2

## First step:

It takes the aligned BAM files from the previous step and performs the actual biological discovery: identifying which genes are spliced differently in young versus aging liver cells.

1. Metadata Preprocessing: It parses your liver metadata CSV to create a "map" that tells BRIE2 which BAM file belongs to which cell, and labels them as Group 0 (Young, 3m) or Group 1 (Aging, 18m/24m).

2. Environment Hotfix: It "injects" a missing software dependency (tf-keras) into the Singularity container at runtime. This is a critical technical fix to prevent the Bayesian modeling engine (TensorFlow) from crashing.

3. Phase 1: brie-count (Quantification): It scans every cell's BAM file and counts how many RNA-seq reads support the "inclusion" of an exon versus the "skipping" of an exon.

4. Phase 2: brie-quant (Statistical Modeling): This is the "brain" of the operation. It uses a Bayesian model to calculate the PSI (Percent Spliced In) for every gene and runs a Likelihood Ratio Test (LRT) to see if Age significantly changes that ratio.

### Parameters:

* -f ${FEATURE_FILE} (Sequence Features):

Reason: This is a unique power of BRIE2. It uses sequence-derived features (like RBP binding motifs) as a "prior" to help the model make better guesses for cells where the read depth is low.

* --interceptMode gene:

Reason: This accounts for the fact that every gene has a different "baseline" splicing level. It makes the model much more accurate at detecting changes caused by age rather than just gene-to-gene differences.

* --LRTindex 0:

Reason: You want to perform the Likelihood Ratio Test specifically on your first metadata column: Age. This generates the p-values and FDR you need to identify significant aging genes.

* --batchSize 300000:

Reason: This controls how many data points are fed into the optimization engine at once. This value balances the speed of the calculation against the amount of RAM available.

## Second step:

This is a Quantification-Only run. It assumes the counting is already done and focuses entirely on the Bayesian regression model. It looks at the relationship between your cell metadata (Young vs. Aging) and the splicing counts to calculate:

* PSI (Ψ): The Percent Spliced In for every gene in every cell.
* Effect Size: How much the age of the mouse actually "pushes" the splicing ratio.
* LRT (Likelihood Ratio Test): A statistical score that measures the confidence that "Age" is the reason for the splicing change.

It transforms raw read counts into a structured biological results file (brie_quant_results.h5ad). This file is the one you eventually load into your Jupyter Notebook to find your "Master Regulator" splicing factors like Hnrnpa2b1 and Srsf2.

# Intron retention annotation file creation

Summary of the BRIEKIT Annotation Pipeline

1. The Goal

The primary goal of this script is to prepare the reference files necessary to run BRIE2 for splicing quantification. Specifically, it identifies potential alternative splicing events—Skipped Exons (SE) and Retained Introns (RI)—across the entire mouse genome and calculates the molecular "signatures" (sequence features) that BRIE2 uses to improve its statistical accuracy.

2. Input & Output Files

- Input Files:
gencode.vM25.annotation.gtf: The master gene map (coordinates of all known genes and transcripts).
GRCm38.primary_assembly.genome.fa: The reference DNA sequence of the mouse genome.
briekit.sif: The Singularity container housing the software.

Output Files (The "BRIE2 Bundle"):
- RI.anno.gtf & SE.anno.gtf: Maps containing the exact coordinates of the alternative splicing events.
- RI.feature.csv & SE.feature.csv: Data tables containing sequence-based features (like splice site strength and GC content) for every event.

3. Key Parameters Used

--types SE,RI: This tells the tool to look for "Skipped Exons" and "Retained Introns" (Intron Retention).

-p 16: Matches the 16 CPUs requested in the SLURM header to allow for fast, parallel processing of the large Gencode database.

--bind /ifs,/data: A critical container parameter that allows the Singularity "virtual environment" to access your specific data folders on the HPC.

4. Why are we NOT applying the filtering yet?

We have intentionally bypassed the briekit-event-filter step for the following reasons:

- Length Constraints: The default filter is designed for exons and automatically discards any "alternative" region longer than 450bp. Since introns are frequently thousands of base pairs long, the filter would likely delete the vast majority of your Intron Retention (RI) data.

- Preservation of Data: Filtering is "destructive"—once a gene is filtered out here, BRIE2 can never see it. By skipping the filter, we ensure a comprehensive mapping of every possible event in the Gencode annotation.

- Downstream Control: It is safer to quantify everything first and then apply filters later (based on read counts or statistical significance) rather than losing potentially valuable long-intron data before the analysis even begins.

## In regards to the briekit performance and output of the annotation and feature (prior) files for the brie2 intron retention quantification:

plicing quantification was performed using BRIE2. For Intron Retention (RI) events, the model was implemented using a flat (uninformative) prior. This approach was chosen because sequence feature extraction for Retained Introns is restricted in BRIEkit v0.2.2 due to the 'exon triplet' requirement, and because the high read coverage typically associated with intronic regions allows for robust, data-driven PSI estimation without the need for sequence-based priors
