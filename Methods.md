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

10x Genomics is a leading single-cell sequencing technology company. Their platform, especially the Chromium system, uses advanced microfluidic and droplet-based methods to capture and barcode thousands to tens of thousands of individual cells for high-throughput single-cell RNA sequencing (scRNA-seq).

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

