# ScanPy

## tl.score_genes

Scanpy’s tl.score_genes function (adapted from the method introduced by Satija et al., 2015 in Seurat which is a Bioinformatic R package) calculates a score that represents the average expression of a target gene set relative to a randomly selected reference set of genes that have similar average expression levels.

1. Calculation of Average Expression (The Signal)

First, for every single cell, it calculates the average expression of the genes in your specific list (e.g., your SenMayo genes).

2. Grouping Genes by Expression Level (The Binning)

It groups (bins) all genes into distinct categories (bins) based on this average expression (e.g., "Very Low," "Low," "Medium," "High," "Very High"), to prevent bias of very high and very low expressed genes deviating the score.

3. Selection of Control Genes (The Background)

For each gene in your target list, Scanpy randomly selects a specific number of "control" genes (default is ctrl_size=50) from the same expression bin.

* Example: If your list contains Gene A (which is highly expressed), Scanpy picks 50 random genes that are also highly expressed to act as the control for Gene A.
* If your list contains Gene B (low expression), it picks 50 random genes that are also low expression.

4. Calculation of Control Score

It calculates the average expression of these thousands of control genes (the union of all controls for all target genes) for each cell, which will be the background.

5. Final Scoring (Subtraction)

The final score for cell i is the difference between the signal and the background

How to Interpret the Result:

* Positive Score (> 0): The cell expresses your signature genes more than it expresses random genes of similar average abundance. The cell is "enriched" for this signature.

* Zero Score (~ 0): The cell expresses your signature genes at roughly the same level as random background noise.

* Negative Score (< 0): The cell expresses your signature genes less than expected (the pathway might be suppressed).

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

### FACS VS DROPLET

| Feature | Droplet-based (e.g., 10x Genomics, Drop-seq) | FACS / Plate-based (e.g., Smart-seq2) |
|----------|----------------------------------------------|----------------------------------------|
| **Throughput** | High — 1,000 to 100,000+ cells per run | Low — 100 to 1,000 cells per run |
| **Depth per cell** | Shallow (500–3,000 genes detected) | Deep (often 8,000+ genes detected) |
| **Transcript coverage** | 3′ or 5′ biased | Full-length transcripts |
| **Doublet rate** | Higher (1–5%) | Very low (sorted single cells) |
| **Ambient RNA contamination** | Common, due to free RNA in droplets | Minimal |
| **Detection sensitivity** | Lower — many dropouts (zero counts) | Higher — detects lowly expressed genes |
| **Noise / Sparsity** | High | Low |
| **Cost per cell** | Low | High |
| **Scalability** | Excellent | Limited |
| **Use cases** | Population-level profiling, discovery of broad cell types | Detailed transcriptomics, isoform analysis, reference atlases |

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

# To predict senescent cells

## hUSI

The hUSI model (human Universal Senescence Index) is a transcriptome-based computational tool designed to robustly predict and quantify senescent cells across diverse biological conditions and cell types.

* hUSI is highly accurate in distinguishing senescent states, even in the presence of batch effects, sparse data or outliers due to its use of the OCLR model.
> The OCLR model, or "One-Class Logistic Regression," is a machine learning algorithm especially suited for tasks where only positive (target class) examples are robustly defined. The OCLR model is trained using transcriptomic data from high-confidence senescent cells (the single, "positive" class).

<img width="874" height="685" alt="Screenshot 2025-09-23 104607" src="https://github.com/user-attachments/assets/9ffe6178-a9e1-42f4-93bf-1ea4e2e5a940" />

Multiple bulk and single-cell gene expression datasets derived from in vitro or in vivo sources were used for the systematic benchmarking of hUSI. They included 31 methods categorized into four types: 13 classical gene markers for senescent cells (referred to as SenMarker), eight widely used senescence-associated gene sets (referred to as SenSet), four senescence scoring methods based on empirical senescence markers and traditional calculation approaches (referred to as TraditionScore) and six senescence scoring methods developed through various machine learning models (referred to as MachineScore).

These comparison analyses confirmed the superior performance of hUSI across cell types, senescence types and sequencing platforms, with a positive correlation to age in in vivo samples further validating its applicability.

<img width="1136" height="587" alt="Screenshot 2025-09-23 101924" src="https://github.com/user-attachments/assets/1a202dab-54e0-4d22-b43b-75525d2e2f7a" />

Also, in advancement of the field:

* Using Perturb-seq technology, hUSI enabled high-throughput identification of potential senescence regulators, which were experimentally validated. Beyond this, hUSI revealed distinct roles of senescence in disease: in COVID-19, it highlighted the detrimental impact of senescence-driven inflammation and tissue damage.
> Perturb-seq is a cutting-edge technology that combines CRISPR-based genetic perturbations with single-cell RNA sequencing (scRNA-seq) to study the effects of gene knockouts or knockdowns at the resolution of individual cells.

**But there are other tools:**

| Model Name           | Description                                                                                         | Approach/Algorithm                          | Key Features                                                                                             |
|---------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------------------------------|
| hUSI                | Human Universal Senescence Index for robust transcriptome-based senescence prediction            | OCLR (One-Class Logistic Regression)       | Quantitative scoring of senescence across diverse cell types and conditions                     |
| SVM, Random Forest, Decision Tree, RSIMCA | Machine learning classifiers trained on bulk RNA-seq data to distinguish senescent vs control samples | SVM showed >99% accuracy with feature selection using mRMR and IFS                 | High accuracy with as few as ~20 genes; validated against gene sets like CellAge and SenMayo       |
| SenePy             | Cell-type-specific scoring platform for senescence using weighted single-cell transcriptomic signatures | Weighted gene signatures and scoring based on signature enrichment                 | Mouse and human reference signatures; captures cell-type specificity of senescence                |
| DeepScence          | Deep neural network for detecting senescent cells in single-cell and spatial transcriptomics data | Deep learning on transcriptomic profiles                                        | Detects senescent cells in spatial and single-cell RNA-seq data; leverages neural networks for accuracy   |

## SenPred

SenPred is a machine-learning pipeline developed to identify cellular senescence specifically in fibroblasts using single-cell RNA sequencing (scRNA-seq) data. It achieves high accuracy (>99% true positives) in detecting senescent cells by analyzing their transcriptomic profiles from both 2D and 3D cultured fibroblasts. 

## Transfer Learning Analyses

Utilize pre-trained gene expression signatures (i.e. SenMayo) or models derived from large, curated datasets to score new scRNAseq datasets for senescence-related expression patterns.

Can leverage subtle coordinated expression changes across hundreds of genes to robustly identify conserved biological processes and SnC populations, even in data with dropout issues, and across tissues and species.

| Feature                        | hUSI                                                       | SenPred                                                  | Transfer Learning Analyses                                |
|-------------------------------|------------------------------------------------------------|---------------------------------------------------------|----------------------------------------------------------|
| Basis                         | OCLR machine learning model using comprehensive senescence transcriptome from bulk and single-cell RNA-seq of multiple cell types and senescence triggers | Supervised ML trained on fibroblast senescence scRNA-seq from 2D/3D cultures, focused on fibroblast senescence classification | Uses pre-trained models or signatures from large datasets to identify senescence patterns in new scRNA-seq data, robust to dropout|
| Applicability                 | Broadly applicable across diverse cell types, senescence types, and sequencing platforms | Context specific, optimized for dermal fibroblasts in 3D culture, limited generalizability outside fibroblasts | Generalizable across tissues and species due to use of broad gene signatures or models          |
| Handles Dropout and Noise     | Robust against data sparsity, batch effects, and outliers | Effective classification despite dropout via ML pattern recognition in specific contexts | Designed to overcome dropout by leveraging subtle coordinated gene expression changes across many genes  |
| Senescent Cell Resolution     | Quantitative scoring (continuous) of senescence state, distinguishes heterogeneous senescent subtypes| Binary classification of fibroblast senescent vs non-senescent cells with very high accuracy (>99%)| Scores and identifies senescent cells using continuous or discrete models, capturing subtle expression changes|
| Biological Insight            | Reveals pathway enrichment, interaction networks, and senescence heterogeneity| Can identify in vivo fibroblast senescence burden, useful for specific tissue studies | Enables discovery of conserved and context-dependent senescence signatures, supports cross-dataset comparisons |
| Model Extensibility           | Easily extended by retraining with new datasets, supports different senescence triggers | Potential for retraining with other cell types but currently limited | Flexible application to newly emerging datasets and cell types via transfer or fine-tuning         |
| Resource/Code Accessibility   | Available with extensive documentation              | Code available on GitHub: https://github.com/bethk-h/SenPred_HDF | Methods typically integrated into broader bioinformatics pipelines or custom implementations     |


# Multiomics

Multimodal omics / Multiomics refers to the integrated analysis of multiple types of "omics" data—such as genomics, epigenomics, transcriptomics, proteomics, metabolomics, and more—collected from the same biological samples, often at single-cell resolution.

<img width="1009" height="697" alt="Screenshot 2025-09-23 130040" src="https://github.com/user-attachments/assets/3063b0ee-1c19-4516-871d-2d2e27ebb869" />


## Spatial multiomics

Refers to technologies that combine the spatially resolved measurement of multiple molecular layers—such as DNA, RNA, proteins, metabolites—within intact tissues, preserving the cellular position and tissue architecture.

* Mass Spectrometry Imaging for Spatial Metabolomics and Proteomics: A technique that maps the spatial distribution of metabolites and proteins in tissue sections without labels, using laser or ion beams to desorb and analyze molecules for imaging their location and abundance.

* Multiplexed Imaging and Immunofluorescence: Methods that use multiple fluorescently tagged antibodies to simultaneously detect and visualize many proteins within tissue or cells, allowing detailed spatial protein profiling.

* Epigenomic Spatial Technologies: Techniques that map chromatin accessibility, histone modifications, or DNA methylation with spatial resolution in tissues, revealing epigenetic regulation in native cellular environments.

* Microfluidics and Barcoding: Technologies employing tiny fluid channels and molecular barcodes to isolate and tag individual cells or tissue regions for spatial multi-omics profiling.

* Computational and Informatics Platforms: Advanced software and algorithms designed to integrate, analyze, and visualize complex spatial multi-omics datasets, enabling biological insight from high-dimensional, spatially resolved data.

# Normalization methods for processing the data

## Counts Per Million (CPM) / Library Size Normalization:

For each cell, the raw count of each gene is divided by the total number of counts in that cell, and then multiplied by a scaling factor (like 1,000,000 for CPM).

Cons:

- Dominated by Highly Expressed Genes: The total count can be skewed by a few highly expressed genes, leading to inaccurate normalization for other genes.

- Doesn't Stabilize Variance: The relationship between a gene's mean expression and its variance changes with expression level. CPM does not correct for this, which can cause issues in downstream analyses like PCA or differential expression.

- Sensitive to Zeros (Sparsity): It does not specifically model the high number of zero counts, which are a mix of true biological absence and technical dropouts.

## Log-Transformation (e.g., Log(CPM + 1))

After calculating CPM, you take the natural logarithm of the values, often after adding a "pseudocount" of 1 to avoid taking the log of zero.

> This is what I did!

Cons: 

- The "Pseudocount" is Arbitrary: The choice of the pseudocount (e.g., 1) can introduce bias, especially for genes with very low counts.

- Doesn't Perfectly Stabilize Variance: While it helps, the log-transformation may not fully remove the mean-variance relationship in scRNA-seq data.

## Scran Normalization (Pooling-Based Size Factors)

Instead of using all genes to estimate library size, Scran first pools cells with similar expression profiles. It then calculates size factors within these pools and de-convolutes them to get robust, cell-specific factors.

Cons: 

- Computationally More Intensive: Can be slower than simple CPM, especially on very large datasets.

- Requires Careful Pooling: The performance can depend on how well the cell pooling step works. If cell populations are very distinct, pooling might be less effective.

## SCTransform (Regularized Negative Binomial Model)

It uses a regularized negative binomial model to estimate gene expression. It directly models the relationship between a gene's mean expression and its variance, effectively removing this technical variation from the data. The output is "Pearson residuals," which can be used directly in downstream analyses like PCA.

Cons: 

- Computationally Intensive: Can be significantly slower and more memory-hungry than other methods, although recent versions have improved this.

- Can Be a "Black Box": The underlying statistical model is more complex, which can make it harder to intuitively understand what's happening to the data.

- Potential to Over-Correct: In some cases, it might remove subtle but real biological variation along with technical noise.

# Batch effect correction methods and tools for removing noise/unwanted signals from the data

## sc.pp.regress_out:

For simple, linear effects and covariates. It is excellent for variables like percent_mt (mitochondrial percentage), n_counts, cell cycle scores, or simple discrete variables like sex. It's easy to understand and implement.

The cons are: When your "batch" variable is heavily confounded with your biological variable of interest. For example, if all your "young" samples were processed in Batch A and all "old" samples in Batch B, regress_out might accidentally remove some of the true aging signal. It also only corrects for linear relationships.

## Harmony, BBKNN, Scanorama:

For complex, non-linear batch effects or integrating multiple datasets. These methods are designed to mix datasets where the batch effect is more complicated than a simple linear shift. They work by adjusting the low-dimensional representation of the data (like the PCA or the neighborhood graph) rather than modifying the expression matrix directly.

The cons are: They are more of a "black box" than a simple regression. They are primarily for integrating different experiments, not necessarily for correcting for a simple biological covariate like sex within a single experiment.

# RNA Velocity

Splicing kinetics per gene: For each gene in each cell, RNA velocity fits a model of transcription, splicing, and degradation based on spliced and unspliced counts, then uses the deviation from the expected steady-state ratio to infer an instantaneous rate of change in expression (the “velocity”).

RNA velocity is a high-dimensional vector that predicts the future state of individual cells on a timescale of hours.

During development, differentiation occurs on a timescale of hours to days, which is comparable to the typical half-life of mRNA. The relative abundance of nascent (unspliced) and mature (spliced) mRNA can be exploited to estimate the rates of gene splicing and degradation,  without the need for metabolic labelling, as previously shown in bulk.

The substantial number of intronic molecules (from all most sequence protocols that found 15-25% unspliced intronic sequences) and their correlation with the exonic counts suggest that these molecules represent unspliced precursor mRNAs. This was confirmed by metabolic labelling of newly transcribed RNA9 followed by RNA sequencing using oligo-dT-primed  single-cell-tagged reverse transcription (STRT).

* To quantify the time-dependent relationship between the abundance of precursor and mature mRNA, we assumed a simple model for transcriptional dynamics, in which the first time derivative of the spliced mRNA abundance (RNA velocity) is determined by the balance between production of spliced mRNA from unspliced mRNA, and the mRNA degradation.

The estimation of the gene-specific equilibrium coefficient γ is performed using regression on the extreme expression quantiles, ensuring robust estimation even when most of the observed cells are outside of the steady state.

<img width="1380" height="980" alt="image" src="https://github.com/user-attachments/assets/58bb19a2-36eb-402a-90b9-707d1665e843" />

> Orange line: the equilibrium line u = γs representing the steady-state ratio between unspliced (u) and spliced (s) mRNA.
> Blue curve (Induction): when transcription rate α increases, unspliced mRNA rises first → points lie above the equilibrium line.
> Green curve (Repression): when α decreases, unspliced mRNA drops first → points lie below the equilibrium line.

This demonstrates how the relative abundance of unspliced vs. spliced transcripts indicates whether a gene is being induced or repressed, forming the basis of RNA velocity.

* However, 11% of genes showed distinct slopes in different subsets of tissues, suggesting tissue-specific alternative splicing  or degradation rates.

To accommodate genes observed far outside of their steady state, we also developed an alternative fit based on gene structure

Cell-specific RNA velocity estimates provide a natural basis for quantitative modelling of cell fates. Metabolic labelling showed that for most genes, changes in the spliced/unspliced ratio would be detectable after 10–100 min

The effective timescale of extrapolation, on the other hand, depends on the biological process that is analysed. Given the linear nature of the extrapolation, however, this predictive timescale will depend on the shape of the gene expression trajectory.

Verified on:
* Bulk: time course of bulk RNA-seq measurements of the circadian cycle in the mouse liver.
* Single-cell: single-cell  mRNA-seq data of mouse chromaffin cells13, obtained using SMARTseq2. _Among many other_

Failures in specific cases had several apparent causes, including genes observed exclusively far from equilibrium, uneven contribution of non-coding transcripts, and alternative splicing leading to multiple rates of γ across the measured populations.

The pipeline to perform this analysis is velocyto.py or STARSolo.

Both tools produce an "unspliced" (intronic) count matrix and a "spliced" (exonic) count matrix.

- An unspliced read is essentially a read that maps to an intron.

- In the context of RNA Velocity, we assume these are nascent (immature) RNAs that are in the process of being made.

- In the context of Intron Retention, we assume these are mature RNAs where the intron was never removed.

- The Limitation: Neither velocyto nor STARsolo are "event-aware." They will tell you that Gene X has 100 intronic reads, but they won't usually distinguish which specific intron is being retained if a gene has ten introns. They aggregate all intronic signal at the gene level.

# Splicing Analysis

Splicing analysis measures how different exon–intron combinations are used to produce RNA isoforms from the same gene, usually by quantifying relative usage of alternative segments or junctions.

### Measurements:

* Percent / proportion spliced-in (PSI, Ψ): Fraction of transcripts that include a specific alternative element (e.g., cassette exon, retained intron, alternative splice site) among all transcripts in the data (meaning the ones that either include or skip it).

* Junction or intron usage: Relative read counts assigned to alternative splice junctions or introns within a locus (e.g., proportion of reads using donor A vs donor B), which can be aggregated into event-level or isoform-level measures.

### Features:

* Event-level patterns: Usage of specific AS categories such as exon skipping, intron retention, alternative 5'/3' splice sites, and mutually exclusive exons, often summarized per event, gene, or sample

* Transcript / isoform composition: Relative abundances of full-length isoforms or splice graph paths, giving a distribution over transcript structures per gene and enabling comparison of isoform usage across conditions or cell types.

## scQuint

a toolkit for the quantification, visualization, and statistical inference of alternative splicing in full-length scRNA-seq data without the need for annotations.

Adapted from a splicing analysis tool for bulk: LeafCutter, because its quantification yields an embedding that displays less clustering by plate than other methods.
> the adaptation was restricting to alternative introns which share a common 3’ acceptor site, thereby the alternative splicing events would be equidistant from the 3' end of the transcripts and that are less affected by the coverage bias.

Event type: scQuint defines events as groups of “alternative introns” that share a common 3′ acceptor site (so they all end at the same acceptor but start at different donor sites).

The goal was to: quantify transcript variation in a fashion that would be more robust to coverage differences along the transcript, since they observed that Smart seq 2 data frequently contain sizable fractions of genes with coverage that decays with increasing distance from the 3' ends.

This tool also allows for alternative intron quantification to easily discover novel alternative splicing events, without need for annotations.

The statistical model for testing differential splicing across cell types or conditions was a Dirichlet-Multinomial Generalized Linear Model (GLM) coupled with a likelihood-ratio test (adopted from LeafCutter).

They created a setting where transcript coverage decays with distance from the 3’ in one of the two groups, mirroring a pattern we often saw in the real data analyzed for this paper. Here, scQuint outperforms the other tested methods by a wide margin with performance improving at higher coverages, unlike other methods.

They verified that in most of the observed cases splicing variation is able to differentiate cell types just as well as expression levels.

We also note a striking lack of overlap between the most strongly differentially expressed and spliced genes (Table 2), suggesting that expression and splicing are complementary rather than integrated processes.

Cons:
* Not recommended for 10x.
* In the case of even coverage, scQuint, LeafCutter, and BRIE2 perform similarly and do a good job of correctly identifying events, while DTUrtle is slightly behind. scQuint does only slightly worse with low cell counts and low coverage, which is probably a trade-off for the robustness that comes from only using reads from junctions sharing 3’ acceptor sites.

## BRIE

Bayesian regression for isoform estimation, a Bayesian hierarchical model that resolves these problems by learning an informative prior distribution from sequence features.

Event type: BRIE (and BRIE2) primarily models binary alternative events, especially cassette exons, i.e. an exon can be either included or skipped in the mature transcript.

Achieves extremely high sensitivity at low coverage by using informative priors learned directly from data via a (latent) regression model. The regression model couples the task of splicing quantification across different genes, allowing a statistical transfer of information from well-covered genes to less well covered genes, achieving considerable robustness to noise in low coverage.

This architecture effectively enables BRIE to trade off two tasks simultaneously: in the absence of data (dropout genes), the informative prior provides a way of imputing missing data, while for highly covered genes the likelihood term dominates, returning a mixturemodel quantification. For intermediate levels of coverage, BRIE uses Bayes’s theorem to trade off imputation and quantification.

Inputs and evidence: BRIE uses counts of reads that support the exon‑included isoform vs the exon‑skipped isoform (junction reads, exon body reads, etc.), and then uses Bayesian regression to borrow information from features like sequence motifs and gene expression to stabilize ψ estimates in low‑coverage cells.

* BRIE can also be used for differential splicing detection across different data sets. To do so, we compute the evidence ratio (Bayes factor, BF) between a model where the two data sets are treated as replicates (null hypothesis) and an alternative model where the two data sets are treated as separate.

Since BRIE focusses on estimating splicing ratios, it is relatively immune to normalization issues, since it is essentially a relative quantification method.

Cons:
* BRIE’s use of an informative prior when used with an informative prior learned across several cells, may lead to underestimating splicing heterogeneity at low coverage.
* BRIE cannot be deployed on all scRNA-seq protocols (not good for classic 10x), as it assumes that sequenced reads can be distributed along whole transcripts.

***

BRIE: binary exon‑centric ψ per event (inclusion vs skipping), strongly tied to annotations and interpretable cassette events.

scQuint: multi‑way intron‑centric composition per cluster (which intron is used among several alternatives), discovered in an annotation‑free, 3′‑acceptor‑anchored way.

## BRIE2

![13059_2021_2461_Fig1_HTML](https://github.com/user-attachments/assets/8af5b52e-371c-4712-a8ae-5b8aebc08160)

Standard RNA velocity analyses are fully unsupervised, thus discarding available annotations during the (frequently crucial) step of selecting genes for velocity estimates. Instead, we propose to use BRIE2 to detect genes that have differential splicing ratios  (spliced vs unspliced) associated with cell-level covariates, thus providing a biologically  informed approach for selecting features to compute RNA velocities that are associated  with cell transitions. We term these genes as differential momentum genes (DMG), as the  differential splicing ratio implies a departure from the equilibrium between splicing and  degradation rates (i.e. steady-state), likely due to changes in synthesis rate associated with  changes in cell type. Therefore, the DMGs reflect the differential transcriptional activities  between cell groups or states. DMGs detected by BRIE2 are likely to return  more biologically informative angles, thanks to its detection of genes with differential  transcriptional kinetics via the use of annotations.

BRIE2 models exon-skipping events and quantifies exon inclusion ratios (PSI) using reads over exons and splice junctions corresponding to inclusion vs exclusion isoforms.

BRIE2 is fundamentally designed to handle "two-component" splicing events. While most tutorials focus on Exon Skipping (SE), the model is mathematically agnostic to the type of event as long as it can be framed as a choice between two isoforms.

- How it works: You can treat Intron Retention as a two-isoform event: Isoform 1 (Intron Retained) vs. Isoform 2 (Intron Spliced).

- Implementation: You would need a GTF file that specifically defines the Intron Retention events you want to quantify. You can use the briekit-event utility to generate these annotations from a standard genome GTF.

- Wait for "Official" Support? While the authors state it is "in principle" applicable and possible, most users primarily use it for Exon Skipping. If you use it for IR, ensure your GTF defines the "retained" and "spliced" regions clearly for the brie-count step

# To access SLURM Oeiras

- ssh lucasfaria@slurmnas.igc.gulbenkian.pt

- pass: Estigma12345! 