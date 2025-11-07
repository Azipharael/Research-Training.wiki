_A summary and important thing to note from the paper where my dataset comes from!_

**To use the SENMAYO score effectivelly I need to perform comparative analysis!**

# Comparative analysis

* To do this I need to compare different groups: young vs old, cell type vs cell type, individual vs individual, male vs female

For instance, the study demonstrates that the SenMayo gene set is significantly more enriched in older individuals compared to younger ones and that the score decreases after the administration of senolytic drugs (drugs that clear senescent cells).

## Enrichment Scores (ES) and Normalized Enrichment Scores (NES): 

These indicate a greater presence of senescent cells. For example, the paper notes that aged mouse brain cells and specific human bone marrow cell clusters had higher enrichment scores for the SenMayo gene set.

## Statistical Significance (p-value): 

A low p-value (typically less than 0.05 or 0.01) suggests that the observed enrichment is statistically significant and not due to random chance. The paper does mention that in GSEA analyses, p-values under 0.25 are considered potentially significant.

# Methods:

## FACS-Based Method

For the FACS-based approach, single cells were sorted into microtiter well plates. This method allows for higher sensitivity and captures full-length transcript information. Key aspects of this workflow include:

* Cell Sorting: Fluorescence-activated cell sorting was used to isolate individual cells. 
* cDNA Synthesis: The Smart-seq2 protocol was utilized for cDNA synthesis, which is known for its high sensitivity and ability to capture full-length transcripts.
* Library Preparation: An in-house version of the Tn5 tagmentation method was used for library preparation.

This approach is particularly valuable for in-depth characterization of specific cell populations and for applications where full-length transcript information is crucial, such as identifying different isoforms of a gene.

###  Sorting Process:

The cell suspension, from tissue embeded in a liquid suspension (PBS - phosphate buffered saline buffer), is directed into the FACS machine, which funnels the cells into a stream so they pass one-by-one through a laser beam. The laser excites the fluorescent labels, which are antibodies, on each cell (but it is not required to use antibodies). Detectors measure the light scattered and the fluorescence emitted, providing information about the cell's size, granularity, and the markers it expresses.

Based on this information, the instrument applies a precise electrical charge to the droplet containing the cell of interest. As the charged droplet passes through an electric field, based on its charge it is deflected into a specific collection vessel. For this study, the instrument sorted single, individual cells directly into the wells of 384-well microtiter plates, with each well containing the necessary reagents to immediately lyse the cell and stabilize its RNA.

#### In the paper:

For most organs, single cells were selected with forward scatter, and dead cells and common cell types were excluded with a single colour channel, often by using viability dyes (e.g., propidium iodide or DAPI) that only penetrate dead or compromised cells.  
> Forward scatter (FSC) measures the size of cells as they pass through the laser beam. 

Combinations of fluorescent antibodies were used for most organs to enrich for rare cell populations. These antibody panels differ by organ to target unique cell types based on known marker expression. Cells positive for combinations of these markers are positively selected, enriching for cell subsets of interest.

This step is critical in downstream Smart-seq2 by FACS workflows to ensure high purity, viability, and specificity of isolated cells for subsequent RNA profiling.

## Droplet-Based Method

The droplet-based method, on the other hand, was employed for high-throughput analysis, enabling the profiling of a large number of cells. The key features of this method are:

* Cell Encapsulation: The GemCode Single-Cell Instrument from 10x Genomics was used to capture single cells in droplet emulsions.
* Library Construction: The scRNA-seq libraries were constructed using the GemCode Single-Cell 3' Gel Bead and Library V2 Kit. This method focuses on the * 3'-end of transcripts, which is sufficient for gene expression counting.

The high-throughput nature of this method allows for a broad survey of cellular diversity within tissues and organs.

### Cell Encapsulation

Loading the Chip: Three different components are loaded into a microfluidic chip:
* The suspension of single cells from a dissociated mouse tissue.
* A suspension of "Gel Beads," which are microscopic hydrogel beads, that are precisely engineered to carry millions of copies of barcoded oligonucleotides. These oligonucleotides are short DNA sequences that contain several key elements: a cell-specific barcode, a unique molecular identifier (UMI), and a primer (commonly a poly(dT) sequence to capture mRNA.
* Immiscible oil, which serves as the continuous phase in which the aqueous droplets are formed.

Droplet Formation: Inside the chip, these three streams are brought together at a channel junction. The instrument carefully controls the flow rates so that as the streams meet, the oil pinches off small, consistent volumes of the aqueous solution, forming droplets.

Capturing Single Cells: The concentration of cells and gel beads is carefully calibrated so that, by random chance (following a Poisson distribution), the vast majority of droplets that contain a cell will contain only one cell and only one gel bead. Most droplets will be empty, and a very small fraction might contain two cells, which are typically filtered out during data analysis (doublets).

<img width="1154" height="762" alt="image" src="https://github.com/user-attachments/assets/e29ea7c0-8e90-4d58-a92e-23e50d11b9f5" />
> Workflow for droplet (top) and plate-based (bottom) single cell sequencing technologies. (Probst et. al 2022)

***
## 10x genomics

Uses microfluidic droplet technology to enable high-throughput analysis of thousands to tens of thousands of individual cells per run at single-cell resolution.

Once a droplet is formed, it becomes a GEM. The cell is lysed, often through a combination of chemical agents included in the cell suspension buffer and the contents of the Gel Bead which can include lysis agents. The released mRNA, which has a polyadenylated (poly-A) tail, is then captured by the poly(dT) primers on the surface of the Gel Bead. Following this capture, a reverse transcription reaction is performed within the droplet to convert the captured mRNA into more stable complementary DNA (cDNA). During this process, the cell-specific barcode and the UMI from the Gel Bead's oligonucleotides are incorporated into the cDNA.

***

## Smart-Seq 2 Protocol:

Reverse Transcription: Inside the well, the cell is lysed to release its messenger RNA (mRNA). A primer, which binds to the poly(A) tail found on most mRNA molecules, initiates the synthesis of the first strand of complementary DNA (cDNA) using an enzyme called reverse transcriptase.

Template Switching: When the reverse transcriptase reaches the 5' end of the mRNA, it naturally adds a few extra non-template nucleotides (cytosines), referred as a terminal transferase activity. A specially designed "Template-Switching Oligo" (TSO), which has a guanine-rich end, then binds to these cytosines. The reverse transcriptase enzyme "switches" from the mRNA template to the TSO template and continues synthesizing the cDNA. The TSO can contain riboguanisines to counter the effects of strand invasion. 

Amplification: This clever process results in full-length single-stranded cDNA molecules that have universal primer sequences at both ends, because the sequence of the primer that bound to the mRNA first and the sequence from the TSO are the same. These known sequences are then used to amplify all the cDNA from the cell using PCR (Polymerase Chain Reaction).

So before starting the sequencing we have full length cDNA strands that cover the whole transcript. But to utilize them efficiently they need to prepared, and for that we do tagmentation to facilitate the streamlined preparation of sequencing libraries from DNA or cDNA for NGS applications. In the paper they used the Nextera workflow which is a DNA library preparation technology developed by Illumina that uses tagmentation.
> Tagmentation is a DNA library preparation technique used in next-generation sequencing (NGS) workflows that simultaneously fragments DNA and attaches adapter sequences in a single enzymatic step using a transposase enzyme, typically Tn5, loaded with sequencing adapters.

Notably Smart-seq 2 does not include the utilization of UMIs (that allow users to control for PCR amplification biases in silico while maintaining full-length transcript coverage), but Smart-seq 3 does.
> Unique Molecular Identifiers (UMIs) are short, random nucleotide barcodes attached to each RNA or DNA molecule during sequencing library preparation, before PCR amplification. This tagging allows for each original molecule to be individually identified, enabling powerful correction for PCR bias, improved quantification of original transcripts, and accurate counting even in cases where multiple amplification rounds are required—such as in single-cell RNA sequencing.

Also, SS3 remains time-consuming, requiring careful fine-tuning to reach the appropriate balance between internal and UMI-containing reads.

## Smart-seq 3 xpress

Smart-seq3xpress is a streamlined, miniaturized, and cost-effective version of the Smart-seq3 protocol designed for full-length single-cell RNA sequencing. It retains the high sensitivity and full-transcript coverage of Smart-seq3 but substantially reduces reagent use and shortens library preparation time, enabling higher throughput at lower cost.

## FLASH-seq

The method is compatible with plate-based formats.

This is a full-length single-cell RNA sequencing (scRNA-seq) method with increased sensitivity and reduced hands-on time compared to Smart-seq3, and was built on deliberate modifications and improvements on the SS2 protocol.

* Integrates fast library construction with UMI tagging (especially in FS-UMI, which is the inclusion of UMIs on the TSO sequence), providing high sensitivity and accurate quantification.​
* Compatible with molecule counting, enables robust full-length transcript analysis, and is cost-effective and automatable.​
* Yields more genes and isoforms, particularly in low-input cell types, than SS2/SS3 alone—especially when the FS-UMI variant is used.

Specically:
* combined reverse transcription (RT) and cDNA preamplification
* replaced the Superscript II reverse transcriptase with the more processive Superscript IV (SSRTIV) and shortened the RT reaction time
* increased the amount of dCTP (DNA building blocks) to favor the C-tailing activity of SSRTIV and boost template-switching reaction
* replaced the 3′-terminal locked nucleic acid guanidine in the template-switching oligonucleotide (TSO) (prone to cause strand invasion) with riboguanosine
* * Strand invasion happens when the unique molecular identifier (UMI) sequence in the template-switching oligonucleotide (TSO) causes mispriming by invading or annealing to complementary sequences upstream on the cDNA, leading to false priming events.

Although FS-LA and Smart-seq3xpress share several similarities, we are of the opinion that the use of oil to prevent reagent evaporation, the minute reaction volume, the longer RT reaction and the separation of RT and PCR make Smart-seq3xpress more complex and less user-friendly than FS.

## VASA-seq

The method is compatible with both plate-based formats and droplet microfluidics, but has been designed with the droplet highthrouput in mind.

* Focused on high sensitivity and versatility for full-length transcript and isoform discovery, also supporting UMI integration for molecule counting if desired.​
* Rival FLASH-seq in capability for single-cell isoform and SNP-level analysis, especially suited for rare cell types or minute samples needing exhaustive transcript coverage and error correction.​
> VASA-seq starts with an initial fragmentation step to break down all RNA molecules uniformly. After fragmentation, all RNA molecules are poly(A)-tailed using terminal transferase. This step enables the capture of both polyadenylated and non-polyadenylated RNAs, broadening the transcriptome coverage far beyond what traditional SMART-seq2 does (which relies solely on poly(A) tail selection).

* Workflows are miniaturizable and automatable, ideal for high-resolution studies requiring absolute quantification or intricate isoform/splicing profiling.

Through fragmentation and tailing, VASA-seq captures the entire transcriptome, including coding mRNA, non-coding RNA, pre-mRNA, and unspliced transcripts—something that the original SMART-seq2 protocol does not fully achieve.

This approach allows for more comprehensive detection of splicing variants, intronic reads, and non-polyA RNAs, providing a more global view of the cell's transcriptome.

Because of the initial RNA fragmentation step, VASA-seq does not generate full-length, contiguous cDNA molecules. Instead, it produces a collection of shorter cDNA fragments representing different parts of the transcripts.

Because VASA-seq detects full-length transcripts and larger amounts of unspliced RNA due to the poly(A) tailing of RNA fragments across the transcript length, it can detect nascent transcripts at higher rates than other methodologies

## Comparisons:

FLASH-seq is more a streamlined, optimized evolution of Smart-seq2/3 focused on speed, sensitivity, cost, and correction of protocol issues like strand invasion.

VASA-seq is built on Smart-seq2’s foundation but innovatively modifies the protocol to profile total RNA at single-cell resolution by fragmenting and tailing all RNA, allowing capture of diverse RNA molecules (coding and non-coding) missed by original protocols, essentially expanding the transcriptomic scope significantly.

In contrast, FLASH-seq and Smart-seq2/3 aim to generate full-length cDNA from intact RNA molecules, preserving complete transcript structures, which is optimal for isoform and mutation detection.​

VASA-seq's fragmentation step makes it more akin to 3′ or total RNA methods that analyze transcript regions rather than entire transcripts in one contiguous sequence.

| Method           | Transcript Coverage                           | RNA Targets                      | Coverage Evenness           | Plate/Droplet Support      | cDNA Yield                  | Protocol Complexity                  | Strength                                         |
|------------------|-----------------------------------------------|---------------------------------|----------------------------|----------------------------|-----------------------------|-----------------------------------|--------------------------------------------------|
| FLASH-seq (2022)       | Full-length, uniform across gene               | Polyadenylated mRNAs             | Most even exon coverage     | Plate                      | High                        | Medium                            | High sensitivity, splicing isoforms detection, low bias |
| VASA-seq (2022)        | Fragmented, transcript-wide (not contiguous full-length) | Both polyA+ and non-polyA RNAs including nascent/unspliced | Slightly less even exon coverage | Plate/Droplet (adapted)    | Moderate                    | High                             | Comprehensive total RNA, nascent transcripts detection      |
| Smart-seq2/3     | Full-length polyA+ transcripts                  | Polyadenylated mRNAs             | Moderate, some bias         | Plate                      | Moderate                    | Medium                            | Full-length coverage with UMIs in SS3, improved quantification |
| Smart-seq3xpress (2022) | Full-length transcripts with 5′ UMIs            | Polyadenylated mRNAs             | High, similar to Smart-seq3 | Plate                      | High                        | Low-Medium                       | Scalable, low cost, miniaturized, high sensitivity, isoform and allelic resolution |
| 10x Genomics     | 3′ or 5′ end sequencing (not full-length)       | Polyadenylated mRNAs             | Moderate, UMI-enabled       | Droplet                    | High                        | Low                              | Ultra-high throughput, scalable, cost-effective, UMI-based accurate quantification   |

***

## PLATE VS DROPLET

* Flexibility for Multi-Omics and Additional Assays:

In plate-based workflows, individual cells can be sorted into wells via FACS, enabling integration with protein marker measurements or DNA sequencing from the same cell. It also allows freezing or archiving of cDNA for future studies, useful in clinical or rare sample contexts.

* Lower Throughput but Higher Quality per Cell:

Plate-based methods process hundreds to a few thousand cells, as opposed to droplet methods that profile tens of thousands. This trade-off benefits sensitive applications requiring full-length information or detailed splicing analysis rather than large-scale population profiling.

* Handling and Cost:

Plate-based workflows require more manual handling and specialized equipment (FACS sorters), resulting in higher labor and cost per cell compared to droplet microfluidics, which are more automated and scalable. Which is why there has been a focus on reducing costs and streamlining these workflows (FLASH-seq and Smart-seq 3 xpress).

| Feature                    | Droplet-based                          | Plate-based                 |
|----------------------------|-------------------------------------|-----------------------------|
| Detected genes per cell [6] | 200-5000                            | 4000 ~ 8000                 |
| Detected cells [9]          | 1k-10k per run                     | 1 cell per well             |
| Processing time [9]         | ~9-10 h                            | ~25 h                      |
| Type of RNA analyzed        | 3’ – or 5’ end cDNA                | Full-length cDNA            |
| Others                     | Require immediate processing, UMI-based | Enable collection months before processing |

> Table summarising pro et contra of droplet versus plate-based techniques (Probst et. al 2022)

***

# Data Structure

Droplet data is composed of 6 age groups, while FACS is only 3 (3/18 and 24 months).

# Annotation

Data from the 3-month time point—which has previously been published and constitutes the Tabula Muris was used as a basis from which to perform semi-automated cell-type annotation of the data from the additional time points.

# Batch correction

To investigate whether cell annotations were consistent across the entire organism, we used the bbknn batch-alignment algorithm to correct for method-associated batch effects.

# Cellular composition

Because dissociation does not affect all cell types in a tissue equally, changes in the relative composition of a given cell type with age are more meaningful than comparing proportions of different cell types at a single age.

* Bladder: proportion of bladder urothelial cells increases with age. stromal-associated genes (Col1a1, Col1a2, Col3a1 and Dcn) are downregulated while epithelial-associated genes (Krt15, Krt18 and Sfn) are upregulated supporting the compositional observations. The decline of the endothelial population suggests that bladder ageing in mice might be associated with lower organ vascularization. The increase in the leukocyte population could indicate an inflammatory tissue microenvironment. old leukocytes show increased expression of pro-inflammatory markers—such as Cd14, Lgals3 and Tnfrsf12a—and decreased expression of anti-inflammatory markers such as Cd9 and Cd81.

* Kidney: decrease in the relative abundance of mesangial cells, capillary endothelial cells, loop of Henle ascending limb epithelial cells and loop of Henle thick ascending limb epithelial cells. . Both mesangial cells and capillary endothelial cells are core glomerular cells, and the reduction in their relative abundances with age together with a tissue-wide reduction of Egf and Atp1a1 expression suggest an impaired glomerular filtration rate. As with Atp1a1, we see that the expression of Umod increases in a cell type that becomes less abundant with age, leading to an overall reduction of its expression in the organ. 

* Spleen: proportion of T cells decreases with age while the relative amount of plasma cells increases. This is supported by the upregulation of B cell and plasma cell marker genes. Age-related decline of T cell populations has been associated with increased risk of infectious disease and cancer, and our results suggest that such a decline might also occur in the spleen and the mammary gland.

* Liver: age-related decrease in the relative number of hepatocytes, which is supported by the reduction in the expression of albumin. Differential gene expression analysis revealed an increased immune signature, as illustrated by the overexpression of H2-Aa, H2-Ab1, H2-D1, H2-Eb1, Cd74, Lyz2 and others. LSECs have been found to have a reduced endocytic capacity in aged livers, and it has been suggested that LSECs proliferate after injury or that bone-marrow-derived LSEC progenitors are recruited to the liver. This suggests that changes in the gene signatures of LSECs with age are closely linked with the function of these cells in immune response.

* Immune system: changes in clonality for both B cell and T cell repertoires are noteworthy, because they suggest that the immune system of a 24-month-old mouse is less likely to respond to new pathogens. This corroborates literature reports suggesting that older individuals have a higher vulnerability to new infections and lower benefits from vaccination compared with younger individuals.

# Genomic Instability

We focused on genes that were expressed in at least 75% of cells for each age group within a particular tissue, and observed an age-related increase in the number of mutations across all of the organs we analysed. 