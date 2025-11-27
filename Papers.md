| Study / Reference                      | Organism | Tissue(s)                              | Technology                       | Notes                                                                 | Reference                                    |
|----------------------------------------|----------|--------------------------------------|----------------------------------|----------------------------------------------------------------------|----------------------------------------------|
| **Tabula Muris Senis (2020)**          | Mouse    | 23 tissues      | FACS (Smart-seq2) + Droplet (10x)      | Large multi-organ atlas >350k cells across lifespan                | [PMC8240505](https://pmc.ncbi.nlm.nih.gov/articles/PMC8240505/)                           |
| **PanSci Atlas (Zhang et al., 2025)**   | Mouse    | >20 tissues                         | Droplet (10x)            | 21 million+ cells, broad multi-tissue profiling                     | [Science 2025 ](https://www.science.org/doi/10.1126/science.adn3949)                         |                        
| **AgeAnno (2023)**                       | Human    | Multiple human tissues               | Various (scRNA, scATAC, etc.)    | Aggregates diverse datasets, human aging multi-tissue atlas        | [Nucleic Acids Res 2023  ](https://academic.oup.com/nar/article/51/D1/D805/6749541?login=false)            |                        
| **HCATA (2025)**               | Human    | Multiple human tissues                     | Various scRNA methods             | Comprehensive human aging atlas                                       | [Nat Comm 2025](https://www.nature.com/articles/s42003-025-08845-8)                        |
| **Kimmel et al., (2019)**                  | Mouse    | Kidney, Lung, Spleen                | scRNA-seq                       | >50,000 cells profiled in 3 tissues; common and unique aging features across cell types | [PMC6886498](https://pmc.ncbi.nlm.nih.gov/articles/PMC6886498/)                           |
| **HuTAge (2024)**          | Human    | Multiple human tissues                    | FACS (Smart-seq2) + Droplet (10x)  | Comprehensive age-dependent transcriptomic modules across human tissues | [BioRxiv 2024](https://www.biorxiv.org/content/10.1101/2024.08.07.606269v1.full.pdf)          |

1. Tabula Muris Senis (scRNA-seq)
* Drop-seq (Droplet + 10x seq)
* FACS + Smart-seq 2

Tissues:
* Aorta / BAT (Brown Adipose Tissue) / Bladder / Brain Myeloid and Non Myeloid/ Diaphragm / Fat / GAT (Gonadal Adipose Tissue) / Heart / Kidney / Large Intestine / Limb Muscle / Liver / Lung / MAT (Marrow Adipose Tissue) / Mammory Gland / Marrow / Pancreas / SCAT (Subcutaneous Adipose Tissue) / Skin / Spleen / Thymus / Tongue / Trachea

"The Tabula Muris Senis is a comprehensive resource for the cell biology community which offers a detailed molecular and cell-type specific portrait of aging."

***

2. PanSci Atlas (snRNA-seq)
* EasySci: Sequencing protocol like Smart-seq 2. It employs combinatorial indexing to barcode nuclei in a high-throughput manner without requiring physical cell isolation methods like FACS or microfluidic droplet encapsulation.

It is a sequencing protocol optimized for large-scale, cost-effective single-cell transcriptome profiling. Highly scalable, less reliant on microfluidics or FACS.

Tissues: Brain / BAT / Stomach / Kidney / Jejunum / Ileum / Colon / Perigonadal adipose tissue / Muscle / Inguinal adipose tissue / Duodenum / Liver / Lung / Heart

"PanSci provides a comprehensive catalog of aging-related cell population changes, featuring a balanced representation of replicates across sexes, a broader age range, and substantially larger cell numbers compared with existing studies."

"Of note, the number of transcripts detected per nucleus in our dataset is lower than in Tabula Muris Senis (TMS) (a median of 5930 UMIs), likely because of differences in sequencing depth [8950 reads per cell in PanSci versus 850,000 reads per cell in TMS fluorescence-activated cell sorting data and assay type (nuclei in PanSci versus whole cell in TMS)"

https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE247719

https://cells.ucsc.edu/?ds=mouse-pansci

***

3. AgeAnno (scRNA-seq/scATAC):

_Data was collected, not generated_: collected from Genage, AgingAtlas, Opengene, Digital ageing atlas, Gene Ontology, and an aging study by Chatsirisupachai et al. based on GTEx data.

* scATAC: technique used to profile chromatin accessibility at the single-cell level across the genome. Not relevant to our study.

Tissues: 28 healthy tissues (doesn't specify which)

"AgeAnno is the first database that systematically characterizes aging-related genes across diverse tissue and cell types in humans by analyzing scRNA and scATAC data"

couldn't find a link for a dataset

***

4. HCATA (scRNA-seq)

_Data was collected, not generated_: 76 publications totaling 92 million cells and 3,475 tissue-level samples across more than 50 tissue types with ages ranging from 0 to 103 years.

HCATA includes a genome browser that allows users to interactively explore age-related differential expression, as well as functions to explore related pathways at the tissue and cell-type level.


***

## covid - human (snRNA-seq)

* On liver, lung heart and kidney.

couldn't understand what sequencing protocol they used but it wasn't 10x or smart seq.

https://singlecell.broadinstitute.org/single_cell/study/SCP1213/covid-19-liver-autopsy-samples

***

5. Kimmet et. al (scRNA-seq)

* Droplet-10x

Tissues: Kidney / Spleen / Lung

"Leveraging matrix factorization and optimal transport methods, we found that both cell identities and tissue environments exert influence on the trajectory and magnitude of aging, with cell identity influence predominating."

***

6. HuTAge (scRNA-seq)

Tabula Sapiens: Droplet+FACS / 10x + Smart-seq 2
GTEx: primarily bulk, but some Droplet + 10x was used

_Data was collected, not generated_: Integration of cross-tissue age-related information from GTEx with the cross-tissue single-cell information from Tabula Sapiens

Tissues: 24 tissues

"HuTAge aims to (i) provide comprehensive cross-tissue and single-cell transcriptomic data, (ii) facilitate the identification of age-related molecular signatures across various tissues and cell types, and (iii) enable the exploration of age-dependent change s in gene expression, cell-cell interactions, and transcription factor (TF) activities. "

***

7. Zhang et. al 2021

https://doi.org/10.7554/eLife.62293

"our analysis highlights the power of scRNA-seq in studying aging and provides a comprehensive catalog of aging-related gene signatures across diverse tissue-cell types. we characterized both shared and tissue-cell-specific aging signatures by doing systematic DEGs"

***

# Datasets:

All on Smart seq 2

## Kidney - Tabula Muris

* 1828 cells
* 3 - 18 - 24 months

## Liver - Tabula Muris 

* 2859 cells
* 3 - 18 - 24 months

## Heart - Tabula Muris

* 9669 cells
* 3 - 18 - 24 months

## Marrow - Tabula Muris

* 14517 cells
* 3 - 18 - 24 months

## VASA-seq - Mice

https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE176588

Droplet based single cell that covers teh whole transcript of both nascent and mature mRNAs.

* Time points cover E6.5, E7.5, E8.5 and E9.5 mouse embryo
* 30 000 cells

## C.elegans

* Young (day one) vs old (day 8)
* dont specify the total number of cells

https://pmc.ncbi.nlm.nih.gov/articles/PMC9016346/#embj2021109633-sec-0002

## Liver Hepatitis - human

* Pre and post treatment, not healthy cells
* 8350 cells

https://singlecell.broadinstitute.org/single_cell/study/SCP2407/single-cell-atlas-of-the-liver-myeloid-compartment-before-and-after-cure-of-chronic-viral-hepatitis#study-visualize

## The single-cell lung cancer atlas (LuCA) -- extended atlas

* 30000 cells not healthy

## 10x splicing paper

RNA-seq data: GSE226225

by characterizing the dynamic changes of the transcriptome of cells undergoing etoposide induced senescence (cancer drug treatment) they discovered two different senescence programms that developed divergentely:

  * one where cells expressed traditional senescence markers such as p16 (CDKN2A) mRNA
  * one where cells expressed long noncoding RNAs and splicing was dysregulated.

clusters 2, 4 and 7 had basically no control cells, 20% of the RS and more than 50% of both IR and ETO. cluster 2 particularly showed the highest levels of oxidative phosphorylation, while 4 was more closely related to the SASP. 7 showed the upregulation of the classic senescent markers. Representing a hetergoneous senescent cell pop with transcriptomic patterns reflecting that.

cluster 6 showed the most distinct transcriptome with expression of long noncoding RNAs, with reduced expression of oxidative phosphorylation and cell death. But low number of cells so there is lack of depth.

Evidence that the proliferation status at the time of senescence initiation affected the path of senescence, as determined based on the expressed RNAs.
* in response to ETO the proliferating cells of clusters 6, 1 and 4 shifted their gene expression toward formation of the DDR population of cluster 2 and later progressed to cluster 5, therein adopting a senescence phenotype. While cluster 0 with cell cycle arrest cells perhaps responded to DNA damage and further transitioned to a senescent phenotype.
* Calculation of the splice ratio for each cell showed increased unspliced RNAs in cluster 5 cells when compared to the rest of the cells
* The discovery of a negative enrichment score of this gene set in cluster 5 cells suggested that these cells expressed reduced levels of splicing factors compared to all other clusters
* Most lncRNAs were selectively elevated in cluster 5

For RNA velocity and splice ratio they used bam files with velocyto.py and the seurat package (R).

## using hUSI

The model relies on specific human gene identifiers. Since mouse and human gene expression profiles differ—even among conserved pathways—simply running mouse data through the model without modification will likely result in errors or inaccurate "low senescence" scores because the model won't find the human gene signatures it is looking for.

This is not recommended unless you validate it yourself. Machine learning models are sensitive to the specific relationships and weighting of features. Orthologous genes often have different baseline expression levels and regulatory networks in mice compared to humans, which could render the pre-trained weights of hUSI invalid.


