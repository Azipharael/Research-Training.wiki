# Sequencing methods

## Bulk RNA Sequencing:

Measures the average gene expression of all cells in a mixed sample. RNA from many cells is extracted, pooled, and sequenced together, providing an overall transcriptomic profile of the tissue or cell population. 

Bulk sequencing masks the variability between individual cells and cannot distinguish subpopulations or rare cell types. It is faster, less expensive, and easier to analyze.

## Single-cell RNA Sequencing:

Analyzes gene expression at the individual cell level. Each cell’s RNA is isolated, reverse-transcribed, barcoded, and sequenced separately, enabling detection of cellular heterogeneity, rare cell types, and distinct cell states or transitions. 

This method is more expensive, labor-intensive, and produces more complex data requiring specialized computational tools.

| Feature                 | Bulk RNA Sequencing                    | Single-cell RNA Sequencing               |
|-------------------------|--------------------------------------|-----------------------------------------|
| Resolution              | Average of cell population            | Individual cell level                    |
| Detection of heterogeneity | Limited                             | High - detects rare subpopulations      |
| Cost                    | Lower                                | Higher                                   |
| Data complexity         | Lower                                | Higher - requires advanced analysis     |
| Sample requirement      | Larger RNA input                     | Very small RNA input (single cells)     |
| Applications            | General transcriptome profiling, biomarker discovery | Cell-type specific expression, developmental trajectories, rare cells |

# What are the leading techniques of each type of sequencing?

## 10x Genomics:

10x Genomics is a leading **single-cell sequencing** technology company. Their platform, especially the Chromium system, uses advanced microfluidic and droplet-based methods to capture and barcode thousands to tens of thousands of individual cells for high-throughput single-cell RNA sequencing (scRNA-seq).

When using 10x Genomics single-cell RNA sequencing technology (which typically captures the 3' end of polyadenylated mRNAs), detecting the gene p16 (CDKN2A), for example, specifically in single cells is challenging. 

This is because the reads obtained are short and biased toward the 3' end of the mRNA, making it difficult to distinguish if the detected p16 transcript is from mature, fully processed mRNA (indicative of protein-coding, functional transcript) or from unspliced, nascent RNA (pre-mRNA) still in the nucleus.

Using **single-nucleus RNA sequencing** (snRNA-seq), where RNA is isolated primarily from the nucleus, can help better understand the differences between processed and unprocessed transcripts because it includes both mature mRNA and pre-mRNA. However, this approach sacrifices total RNA content captured, resulting in fewer reads per cell and potentially missing other transcripts primarily located in the cytoplasm.

| Feature                  | Single-Cell RNA Sequencing (scRNA-seq)               | Single-Nucleus RNA Sequencing (snRNA-seq)          |
|--------------------------|------------------------------------------------------|----------------------------------------------------|
| Source of RNA            | Mainly cytoplasmic RNA (mature, fully spliced mRNAs) | Mainly nuclear RNA (includes unspliced pre-mRNAs)  |
| Gene detection           | Higher number of genes detected per cell             | Generally fewer genes detected per nucleus          |
| Tissue compatibility     | Fresh tissues, requires viable cell dissociation     | Suitable for frozen/archived tissues, hard-to-dissociate samples |
| Sensitivity              | Higher sensitivity to cytoplasmic transcripts         | Higher proportion of intronic reads, captures nascent transcription |
| Sample preparation       | Requires cell dissociation, can induce stress artifacts | Isolates nuclei, reducing dissociation bias       |
| Cell types detected      | May under-represent fragile or difficult cells (e.g., neurons) | Better recovery of difficult cell types             |
| Applications             | Studies requiring high cellular resolution and gene detection | Studies on archived/frozen samples, challenging tissues |
| Limitations              | Dissociation stress, cell viability issues            | Less RNA content, sparse data, fewer transcripts    |


## Illumina:

Based on next-generation sequencing (NGS) platforms, with Illumina being the dominant technology provider for bulk RNA-seq. Illumina's sequencing-by-synthesis technology is widely used for high-throughput, accurate transcriptome profiling from bulk RNA samples.

| Feature                 | Bulk RNA Sequencing (Illumina)           | Single-cell RNA Sequencing (10x Genomics)     |
|-------------------------|------------------------------------------|-----------------------------------------------|
| Resolution              | Average gene expression of many cells    | Gene expression of individual cells           |
| Detection of heterogeneity | Limited; masks cell-to-cell variation   | High; reveals rare cell types and states      |
| Cost                    | Lower                                   | Higher                                        |
| Data Complexity         | Lower; simpler analysis                   | Higher; complex analysis and specialized tools|
| Sample Input Requirement| Larger amounts of RNA needed              | Very small amounts; single cells or nuclei    |
| Throughput              | High throughput with many samples         | High but lower than bulk, limited by cell capture |
| Applications            | Tissue-level expression profiling, biomarker discovery | Cellular heterogeneity, developmental trajectories, rare populations identification |
| Limitations             | Cannot resolve cellular heterogeneity     | Cost, technical complexity, and data noise    |

# Other single cell RNA sequencing alternatives

## Smart-seq2:

Is a plate-based method that captures full-length transcripts from individual cells with high sensitivity and accuracy. It is excellent for detecting low abundance and alternatively spliced transcripts and provides detailed information on transcript isoforms. However, Smart-seq2 typically processes fewer cells per experiment (~hundreds), with higher cost and labor per cell.

| Feature                  | Smart-seq2                                | 10x Genomics                              |
|--------------------------|------------------------------------------|------------------------------------------|
| Transcript Coverage      | Full-length transcripts                   | 3' or 5' end tags only                   |
| Sensitivity              | High; detects low abundance transcripts  | Lower sensitivity; higher dropout rates |
| Cell Throughput          | Low to moderate (hundreds of cells)      | High throughput (thousands to 100,000s) |
| Cost per Cell            | Higher                                   | Lower                                   |
| Isoform and Splicing Info | Detailed isoform and splice variant info | Limited isoform information              |
| Technical Complexity     | Higher; plate-based workflow               | Requires specialized droplet equipment  |
| Data Noise               | Lower                                    | Higher noise, especially for low-expressed genes |

In addition Smart-seq3 is being developed, which is an improved version of the Smart-seq2 single-cell RNA sequencing protocol that offers higher sensitivity, better transcript coverage, and the addition of unique molecular identifiers (UMIs) for more accurate quantification of RNA molecules.

# Techniques to investigate scRNA-seq:

* Trajectory Analysis: transforms static single-cell data into a dynamic, temporal model of cellular processes, offering deep insight into biological complexity and transition mechanisms.

* Clustering and Cell Type Identification: Groups cells with similar gene expression profiles to define cell types or states, providing a baseline for understanding cellular composition and heterogeneity.

* Differential Expression Analysis: Identifies genes that differ between clusters, conditions, or time points, helping understand molecular drivers of biological processes.

* RNA Velocity: Estimates the future transcriptional state of a cell by distinguishing unspliced pre-mRNA from spliced mRNA, revealing directionality in dynamic processes like differentiation.

* Pseudotime Ordering: Similar to trajectory analysis, it orders cells along a continuum based on gene expression to model temporal progression without explicit branching.

* Gene Regulatory Network Inference: Reconstructs transcription factor-target gene interactions from single-cell data to identify regulatory circuitry underlying cell states.

* Cell-Cell Communication Analysis: Uses ligand-receptor expression patterns to infer interactions between cell types, revealing signaling pathways and microenvironment influences.

* Batch Correction and Data Integration: Removes technical variation across experiments or integrates multiple omics layers, enabling more robust conclusions about biological processes.

* Spatial Transcriptomics Integration: Combines scRNA-seq with spatial data to map cell types and states back to tissue context.