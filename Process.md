# WARNING!! 
## NO LONGER THEORETICALLY RELEVANT, THE DATA WAS WRONG
## BUT STILL TECHNICALLY RELEVANT
## SEE NOTEBOOKS FOR THE CORRECT THINGS

# 1. Preprocessing: Step 1 in Code

Output: 

This is where adjacency matrices should go now.
  return AnnData(
sample
Liver    1679
Name: count, dtype: int64
AnnData object with n_obs × n_vars = 1679 × 22899
    obs: 'FACS.selection', 'age', 'batch', 'cell', 'cell_ontology_class', 'cell_ontology_id', 'cellid', 'free_annotation', 'method', 'mouse.id', 'plate', 'sex', 'subtissue', 'tissue', 'well', 'n_genes', 'n_counts', 'louvain', 'cluster_names', 'sample'
    var: 'n_cells', 'means', 'dispersions', 'dispersions_norm', 'highly_variable'
    uns: 'louvain', 'neighbors', 'pca', 'rank_genes_groups'
    obsm: 'X_pca', 'X_umap', 'X_tsne'
    varm: 'PCs'
    obsp: 'distances', 'connectivities'

Cells=1679

Genes=22899

obs=columns added during generation and processing of the data

uns/obsm/obsp=This means PCA, neighbor graph, clustering, and embeddings are already calculated.

That’s why the AnnData object prints “This is where adjacency matrices should go now” — it’s showing the existing connectivity matrices and embeddings. Basically the .h5ad is partially preprocessed.

# 2. QC: Step 2 in Code

Specific gene IDs like Mt and HB can't be used because my data uses Ensembl style IDs, meaning that these prefixes don't match any gene and the counts that they would produce would be zero.

And since the data doesnt provide the gene IDs for mapping, the only option would be to use a lookup table. Since I am more interested in the clustering per cell type, i will skip specific gene counts.

<img width="2538" height="1410" alt="Violin plots of Number of gene counts (left) and Total counts per cell (right)" src="https://github.com/user-attachments/assets/f137ff7a-19b3-4022-804b-0b2c961983a3" />
> These are the violin plots for the full data

Left graph: Number of unique gene counts per cell

Shows how many unique genes were detected with a least one count per cell. The y-axis shows the number of genes and the x-axis shows the individual cells. In this case the larger subset of cells appears to be around 2000 unique genes per cell, with another much smaller subset of cells with 8000 unique genes.

What this means: the larger subset is most likely high quality data, since this is the expected number for smartseq2 data, while the smaller subset may be doublets (two cells captured together) or very highly sequenced cells, which one explanation for such a large increase in unique genes in these cells.

Right graph: Total gene counts per cell

Shows the sum of total reads across all genes in a given cell. The y-axis shows the value of the gene count and the x-axis the cells. Here we have a large distribution of cells that have total gene counts ranging from around 2000 to 4000, with a gradual increase in the number of cells that have a greater total gene count. We see a dropoff in total gene counts, but then we see again a subset of cells with total gene counts around 8000.

What this means: Again we see a main population of cells that have total gene counts of around 2000 to 4000 representing our main high quality population, which is in line with data from smartseq2. This gradual increase could be either doublets or, again, very well sequenced cells that, because they have higher depth, more genes were detected and individualized. Then we have the subset of cells that have total gene counts around 8000 that can be doublets or over sequenced cells.

<img width="4233" height="2073" alt="Violin plots for each batch side by side for each metric" src="https://github.com/user-attachments/assets/668061c4-8257-42be-bfc2-7315901bdaee" />
> These are the violin plots for each metric divided by batch, which are side by side

Shows the sum of total reads across all genes in a given cell. The y-axis shows the value of the gene count and the x-axis the cells. For the unique gene count number violin plot we have similar distributions for both batches. We have a very subtle higher average in the subset around 2000 unique genes in the orange batch in comparison with the blue graph. And again in the subset around the 7000-8000 mark. But again the distributions are very similar. For the total gene count per cell we haev very different distributions per batch. The blue batch shows a large and regular distribution from 2000 to 4000 genes, while the orange distribution shows a gradual increase in the width from 2000 until the max width around 5000 genes. Both distributions drop-off aorund 6000 genes, although the blue batch is more pronounced, and again increase around 7000-8000 genes, although the numerical increase is higher in the blue batch but the overall number is still higher in the orange graph.

What this means: This means that there is a batch effect ocurring due to technical differences in the handling or sequencing of these cells. It is more noticeble in the total gene count per cell metric but we can extrapolate the same conclusions at a lower level of change in the unique gene count per cell metric. It is then recommended to do a batch correction to remove these dependencies to have better and more relevant clustering downstream.

<img width="2316" height="1605" alt="Scatter plot with total counts vs number of genes per cell (coloring by batch)" src="https://github.com/user-attachments/assets/e9396c26-f572-44c3-b0e5-0f8c3ad1a93e" />

Scatter plot graph shows the comparison between total gene counts per cell in the x-axis and number of unique gene counts per cell in the y-axis. There is a higher concentration of cells across the comparison between the two axis around 2000-4000. There is also a subtle but noticeable difference between the two batches where the blue batch is more concentrated in low numbers and the orange batch is concentrated more in large numbers but, again, the difference is minimal. With another subset with mixed batches in numbers around 7000-8000.

What this means: This graph corroborates the information given by the violin plots, with the identification of the subset that could be doublets or over-expressed cells. The subtle difference in the batches could be sufficient for a batch correction, and is caused by technical factors. These could determine a better sequencing and an overall better average of unique and total gene counts for the second batch in comparison with the first batch.

# 3. Doublet Detection: Step 3 in Code

The tutorial says: "We can remove doublets by either filtering out the cells called as doublets, or waiting until we’ve done a clustering pass and filtering out any clusters with high doublet scores."

Since my batch effects were minor but relevant it is recommended to do a doublet detection and possible removal before batch correction since leaving them until after a first clustering pass may create clusters where doublets dominate. And since the amount of possible doublets is smaller than it would be if the differences observed in the QC plot comparisons there is more of missidentifying doublets, in comparison in that case to missidentifying real cells mixed in with the large amount of doublets.

<img width="2889" height="2337" alt="Histogram of doublet predicted score for blue batch" src="https://github.com/user-attachments/assets/d456d963-f4d2-4f1e-b19f-a97d8e46119a" />

<img width="2943" height="1944" alt="Histogram of doublet predicted score for orange batch" src="https://github.com/user-attachments/assets/1780f719-2a59-4960-a466-41dff86da049" />

These are the histograms that show cells based on doublet predicted score per batch. The output of the actual number of boolean values is 4 predicted doublets in the first (blue batch) and 19 for the second (orange) batch. This is in line with the interpretations of the distributions of the violin and scatter plots that saw a higher overall average unique gene counts and total gene counts per cell in the second batch. Since these are small numbers of cells I will remove them from the dataset to improve clustering downstream.

# 4. Normalization: Step 4 in Code

Here I normalized the data based on the metric suggested by the ScanPy tutorial of median count depth with log1p transformation.

After checking we can see this output:

obs: shows all cell-level metadata including:

batch → still available for coloring or batch correction

doublet_score & predicted_doublet → doublet info retained

QC metrics (n_genes, n_counts)

layers: 'counts'
✅ Raw counts are saved in adata.layers["counts"] for reference.

uns: includes 'log1p' → log-transformed normalized data is stored here.

# 5. Feature Selection: Step 5 in Code

Here I want to reduce the dimensionality of the dataset and only include the most informative genes. To identify genes that exhibit high cell-to-cell variability, as these are more likely to be biologically significant and useful for distinguishing different cell types and states.

The result of the output was the selection of 2000, as instructed by the tutorial, highly variable genes (HGV) and the remaining difference of non HGVs.

<img width="1280" height="480" alt="Scatter plot of Highly Variable Genes (HGV) normalized and not normalized" src="https://github.com/user-attachments/assets/f61af329-1cab-4bb0-868b-8a93cb2f256c" />

The left plot (NOT NORMALIZED) shows in the x-axis the average expression level of each gene across all cells and in the y-axis the variability of each gene's expression. Dispersion is a measure of how much the gene's expression varies from its mean value. Typically, genes with higher mean expression tend to have lower dispersion (less variability relative to their mean), which is the trend followed by the grey points ("other genes"). The genes identified as "highly variable genes" (HVGs), marked in black, are those that deviate significantly from this expected trend. They show a higher dispersion than other genes with a similar mean expression level. This indicates that their variability is not just a consequence of their expression level but is likely driven by underlying biological processes.

The right plot (NORMALIZED), where the dispersion values have been standardized. This normalization process typically involves fitting a model to the mean-dispersion trend observed and then calculating a z-score or a residual (difference between the actual point and the model fitted point) for each gene.

What this means: The "highly variable genes" (black dots) are now clearly identifiable as the points with high positive normalized dispersion scores. This plot confirms that the selection has successfully captured genes with variability that is statistically significant above the technical noise and the expected biological variance.

# 6. Dimensionality Reduction: Step 6.1 in Code (before batch correction)

Reduce the dimensionality of the data by running principal component analysis (PCA), which reveals the main axes of variation and denoises the data. I will use only the highly variable genes (HVGs) for PCA. 

<img width="975" height="694" alt="Scree plot PC ranking" src="https://github.com/user-attachments/assets/e9672fa9-bcb8-43fa-b21d-a07ab4617b26" />

This plot gives us how much variance (relative importance) of each principal component. Basically how much information each principal component captures, giving us a better perspective on how much information we can use in downstream analysis. 

You want to keep enough PCs to capture the true biological signal in your data, but discard the later PCs which are more likely to represent technical noise. This plot helps you find the point of diminishing returns.

The plot shows a steep drop for the first several PCs. With the elbow appearing at around P7. This means that the subsequent principalc components have diminishing returns in the amount of variance that the explain. It would be fair to choose only the amount of principal components until the elbow but with the foreknowledge that there are a lot of similar immune cells in this dataset that have smaller and similar populations, a more reasonable choice would be maximum 10 principal components.

<img width="1455" height="480" alt="PCA analysis (PC1_2_3_4) comparing batches (before correction)" src="https://github.com/user-attachments/assets/c33ef486-9cc0-499a-ba7f-ffbe062b73a4" />
> Before batch correction

To further validade the need for a batch correction I investigated whether main variation was being driven by these differences in technical aspects for the two batches. 

Here we see that there is a subtle separation along PC1 and PC2 until the bottom right and top left of the graphs where a distinct separation of cells per batch is observable, even if they follow the same trend. The same can be seen in the graph comparing PC3 and PC4 although here it is even more pronounced, but the batches still all follow the same trend. 

What this means: It further validates the possibility of a better representation of the data after a batch correction. But only necessary in the subset of highly variable genes (HVGs), since I am are only using the HVGs as input for PCA. Applying a complex statistical correction to the rest of the genes can be problematic. The algorithm might try to "correct" what is essentially random technical noise, potentially introducing new, artificial patterns (artifacts) into the data for these genes.

# 7. Batch Correction: Step 7 in Code

Based on the ScanPy recommendations, batch correction was done using scanpy.external.pp.bbknn (Batch Balanced KNN), which directly builds a batch-balanced neighborhood graph working seamlessly with downstream UMAP and clustering.

<img width="640" height="480" alt="Neighbourhood graph before batch correction UMAP" src="https://github.com/user-attachments/assets/5d42a203-401a-41a7-843a-c7ad32e4d4a3" />
> Neighbourhood graph before batch correction UMAP

Here we can see clusters completely dominated by the different batches, which is not what we want and shows to force that the two samples have on the clustering. Further validating the need for a batch correction.

I did a batch correction with the bbknn tool that uses a PCA analysis from before batch correction to develop the batch corrected data.

<img width="821" height="622" alt="Neighbourhood graph for batch corrected UMAP" src="https://github.com/user-attachments/assets/a6b9c738-54c9-4b4c-8300-493d40ae52a8" />
> Neighbourhood graph for batch corrected UMAP

Here we can see thorough mixing of blue dots (batch 0) and orange dots (batch 1). In every single cluster visible on the plot, both colors are well represented. This is the primary goal and the most important indicator of a successful batch correction.

Also note from AI: The correction has not collapsed the data into a single, unstructured blob. Instead, it has revealed a rich and well-defined cluster structure. You can clearly see at least 7-8 distinct "islands" or groups of cells. This strongly suggests that the correction has removed the technical noise while preserving the biological heterogeneity that you want to investigate. Each of these clusters likely represents a distinct cell type or state.

Comparing this to the previous UMAP plots where cells were starkly separated by batch, we can see that that segragation is now gone. 

There is no point to comparing a before and after of the PCA because to validate the correction, I only need to look at the direct output of the correction method, meaning the UMAP created by bbknn. This is because BBKNN (Batch-Balanced K-Nearest Neighbors) does not change the PCA data itself.

Instead, BBKNN works after the PCA step. It takes the uncorrected PCA as input and builds a special, modified neighborhood graph where it connects cells to their neighbors, giving preference to connecting cells from different batches.
 
I do not need to re-run PCA. The purpose of the PCA was to serve as input for BBKNN. Now that BBKNN has created the integrated neighborhood graph, I can use that graph for clustering.

# 8. Clustering: Step 8 in Code

First I will do the clustering based on the Leiden graph clustering method recommended by ScanPy, on the dataset before the batch correction.

<img width="640" height="480" alt="UMAP plot of Leiden clusters before correction" src="https://github.com/user-attachments/assets/a5a1da8f-9f96-428c-befc-aeecc71d42b1" />

Here in the first graph we have a central concentration of clusters that are heavily intermingled, and poorly defined, meaning that they are not necessarily together. These clusters are likely representations of the batch separation instead of true biological heterogeneity.

Now I will do the clustering after the batch correction, to give a definitive answer on the need for a batch correction in our data.

<img width="640" height="480" alt="UMAP plot of Leiden clusters" src="https://github.com/user-attachments/assets/6ae234cc-ca6b-40f1-8e4a-99f684bb9957" />

Here in the second graph we can see that the clusters have a much better definition with more spacing. It is much less likely that these clusters represent the batch variation.

# 9. Cell Annotation: Step 9 in Code

Making a callback to the procedures of the paper, they: "To investigate whether cell annotations were consistent across the entire organism, we used the bbknn batch-alignment algorithm6 to correct for method-associated batch effects. After batch correction, we clustered all cells using an unbiased, graph-based clustering approach and assessed the co-occurrence of similarly annotated cells in the same clusters. For example, cells annotated as B cells or endothelial cells tend to occupy the same clusters irrespective of their tissue of origin or the method with which they were processed."

So far I have used the same batch alignment tool but throughout my analyses, working on a subset of the whole data that they used (only one tissue). 

But how did they annotate the cells?

"Data from the 3-month time point—which has previously been published and constitutes the Tabula Muris5—represents approximately 20% of the cells in the entire dataset, and was used as a basis from which to perform semi-automated cell-type annotation of the data from the additional time points (Fig. 1b, Extended Data Fig. 4b). Using this approach, we were able to automatically annotate more than 70% of the cells. All the automated cell annotations were reviewed and approved by human experts, and the remaining cells were annotated by hand"

"Cell type annotation. To define cell types we analysed each organ independently but combining all ages. In brief, we performed principal component analysis on the most variable genes between cells, followed by Louvain and Leiden graph-based clustering. Next we subset the data for 3 months (Tabula Muris5) and computed how many cell types map to each individual cluster. For the clusters that had a single 1:1 mapping (cluster:cell type) we propagated the annotations for all ages; in case there is a 1:many mapping we flagged that cluster for manual validation. Step-by-step instructions to reproduce this method are available from GitHub. For each cluster, we provide annotations in the controlled vocabulary of the cell ontology57 to facilitate inter-experiment comparisons. Using this method, we were able to annotate automatically (around 1 min per tissue) more than 70% of the dataset. The automatic annotations were then reviewed by each of the tissue experts leading to a fully curated dataset for all the cell types in the Tabula Muris Senis."

Because their dataset was so large, a new procedure had to be made to efficiently annotate the cells. In my case there is no need for that and a conventional annotation will work well.

## 9.1/.2 Exploring Resolution: Step 9.1 and 9.2 in Code

After exploring resolution for the granularity of the clustering of the UMAP Leiden graphs, I chose the conventional 0.50 resolution because it discerned well defined clusters from the data without over simplifying or over complicating.

## 9.3/4 Marker gene set: Step 9.3 and 9.4 in Code

Here the goal is to assign a preliminary identity to your clusters based on existing biological knowledge. It answers the question: "Do my clusters correspond to the cell types I expect to find?".

In the manual annotation of the clusters to the cell types based on this marker set, I only assigned cell types to the clusters that presented above 50% fraction of cells in that group that had a high mean expression of a gene that corresponded with that cell type. I did not assign below 50% because I did not find that this expression was relevant enough in that little fraction of cells.

For the Marker gene set manual annotation on the dataset without batch correction we have this result: 

Finished mapping cluster numbers to cell type names.

Value counts for the new 'cell_type' annotation:

cell_type

* Hepatocyte                      417
* Kupffer Cell                    287
* LSEC                            269
* Hepatocyte/Stellate_mix         238
* T/NK cell                       216
* Hepatocyte/Cholangiocyte_mix    146
* B cell                           83

<img width="2173" height="600" alt="UMAP plot for Leiden Clustering with different clustering solutions (without batch correction)" src="https://github.com/user-attachments/assets/6ea217e9-c7aa-41bb-ad45-1e9b6af63a4f" />

<img width="1599" height="1224" alt="UMAP with manual cell type annotation (without batch correction)" src="https://github.com/user-attachments/assets/e0e4c320-5e60-41eb-9a8c-04397a5bd777" />

The second image is the result of the manual annotation, and as we can see when comparing to the Leiden clusters graph with 0.5 resolution, there are clusters that have been identified as the same cell type. This is most likely an example of a batch effect.

For the Marker gene set manual annotation on the dataset with batch correction we have this result: 

Finished mapping cluster numbers to new cell type names.

Value counts for the new 'cell_type_corrected' annotation:

cell_type_corrected

* Hepatocyte                      549
* LSEC                            280
* Unknown                         246
* T/NK cell                       215
* Hepatocyte/Cholangiocyte_mix    200
* Kupffer Cell                    166

<img width="2173" height="600" alt="UMAP plot for Leiden Clustering with different clustering solutions (with batch correction)" src="https://github.com/user-attachments/assets/04ff80ec-ee41-4a4f-9965-edfff90b0d80" />

<img width="1027" height="930" alt="UMAP with manual cell type annotation (with batch correction)" src="https://github.com/user-attachments/assets/264fb287-7b33-4bdd-9ab6-943e6d852a65" />

The second image is the result of the manual annotation, and as we can see when comparing to the Leiden clusters graph with 0.5 resolution, there are less clusters that share the same cell type with others. Most likely the batch correction fixed this issue, but only to a certain extent. It seems like there is still a cluster that could perhaps use a higher resolution to divide its cells in a better way. Also here we have a cluster that does not correlate with any marker gene. Perhaps because it was a poor choice of marker genes on my side, but for there to be a comparison of annotation between with and without batch correction this marker gene set must be the same. I will try to increase the resolution after corroborating these results with a DEGs annotation analysis, to hopefully have better differentiation and no cluster sharing the same cell type annotation.

## 9.5/6 Differentially expressed genes (DEG) as markers type manual annotation: Step 9.5 and 9.6 in Code

Here the goal is to validate your annotations and discover the most defining features of each cluster in your specific dataset. It answers the question: "What does the data itself say is most special about these groups of cells?".

First of all the ScanPy tutorial suggests using Pseudobulking: It means you computationally "pool" the data. You take all the raw counts from the cells of a single type within one sample and add them together. But this is better for a comparison of cell types between different groups, like sex and age. In my case this is not necessary and the standard sc.tl.rank_genes_groups tool is enough for now.

For the DEG as markers manual annotation on the dataset without batch correction we have this result:

<img width="2400" height="1200" alt="Rank graph of the top marker genes for each cell type compared to other cell types (without batch correction)" src="https://github.com/user-attachments/assets/87f8c4c3-81e4-4469-8bdd-c16a1c502e60" />

<img width="2253" height="843" alt="Annotated Dotplot graph of cell percentage and gene expression for the clusters (without batch correction)" src="https://github.com/user-attachments/assets/4d1f14eb-c966-4d1e-85db-037def2bc587" />

Comparing the first result with the Dotplot of the Marker gene set we can see (clusters):

* B-cell: Cd79a/b / H2-Eb1
Cd79a and Cd79b are part of the B-cell receptor complex and are classical B-lymphocyte markers, expressed throughout B-cell development and maintained in most B-cell neoplasms. (Mason et al., 1995)

H2-Eb1 is part of the MHC class II complex, expressed on antigen-presenting cells, including B-cells. (Zheng et al., 2023) 

* Hepatocyte: Serpina1a/b/c / Ttr / Apoc3
Serpina1 (alpha-1 antitrypsin) is a predominant hepatocyte gene and extensively used as a periportal hepatocyte marker.

Ttr (transthyretin) is produced by hepatocytes and is a classic hepatocyte marker and involved in amyloid diseases.

Apoc3 (apolipoprotein C-III) is also highly hepatocyte-specific and used in single-cell and spatial transcriptomics to mark hepatic cells.

* Hepatocyte/Cholangiocyte: Serpinc1 / Plg / F2
Serpinc1 (antithrombin), Plg (plasminogen), and F2 (prothrombin) are all classic plasma proteins synthesized in hepatocytes. They can be expressed in bipotential hepatoblasts—cells capable of differentiating into both hepatocyte and cholangiocyte lineages, fitting the cluster annotation.

* Hepatocyte/Stellate: Rn45s / Apoa1
Apoa1 is a dominant liver-expressed apolipoprotein and marks hepatocytes but is also implicated in stellate cell interactions in liver spheroid models.

Rn45s codes for ribosomal RNA and is ubiquitous; its overexpression may signal transcriptionally active cells but is not specific for stellate versus hepatocyte identity.

* Kupffer cell: Tyrobp / Ctss / Tmsb4x
Tyrobp (DAP12) is a core microglial/macrophage immune signaling molecule, including in Kupffer cells.

Ctss (cathepsin S) is an immune protease expressed in macrophages and activated hepatic stellate cells.

Tmsb4x (thymosin beta 4) is found variably in hepatic immune populations.

* LSEC: Clec45 / Ptprb / Sepp1
Clec4g (liver and lymph node sinusoidal endothelial cell C-type lectin) is a specific marker for LSECs.

Ptprb (VE-PTP) and Sepp1 (selenoprotein P) are implicated in LSEC function and vascular endothelium, as confirmed in single-cell and comparative endothelial literature.

* T/NK cell: H2K1 / H2D1 / Shisa5
H2-K1 and H2-D1 are MHC class I molecules essential for T-cell antigen presentation and regulate NK cell cytotoxicity.

Shisa5 participates in T-cell signaling and apoptosis and is associated with activated immune phenotypes.

Based on this, most if not all cluster annotations based on the marker gene set are corroborated by the DEGs analysis.

For the DEG as markers manual annotation on the dataset with batch correction we have this result:

<img width="2400" height="1200" alt="Rank graph of the top marker genes for each cell type compared to other cell types (with batch correction)" src="https://github.com/user-attachments/assets/59d4404f-82fe-401a-840b-80d1b37d0de3" />

<img width="2025" height="712" alt="Annotated Dotplot graph of cell percentage and gene expression for the clusters (with batch correction)" src="https://github.com/user-attachments/assets/1e378383-d796-42b2-ac7f-556a7409ef24" />

Comparing the first result with the Dotplot of the Marker gene set we can see (clusters):

* Hepatocyte: Serpina1b/c / Gsta3
Serpina1b/c (isoforms of alpha-1 antitrypsin): Expressed predominantly in hepatocytes and induced during hepatocyte differentiation and liver development.

Gsta3 (Glutathione S-transferase A3): A classic liver detoxification enzyme highly expressed in hepatocytes.

* Hepatocyte/Cholangiocyte: Vtn / Gc / Cyp2F2
Vtn (Vitronectin): Extracellular matrix and plasma glycoprotein produced in the liver with some expression in hepatobiliary cells.

Gc (Group-specific component, Vitamin D binding protein): Classic plasma protein synthesized by hepatocytes and expressed in hepatobiliary lineage.

Cyp2f2: Cytochrome P450 family member; while mainly linked to metabolic activity in hepatocytes, some isoforms and related enzymes can be upregulated during hepatic differentiation or injury responses that involve biliary cells.

* Kupffer cell: C1qc / C1qa / C1qb
C1qc, C1qa, C1qb (Complement C1q subunits): These are classic highly specific markers for tissue-resident liver macrophages (Kupffer cells) and have been confirmed across multiple species and studies

* LSEC: Clec48 / Ptprb / Sepp1
Clec4g/Clec4f/Clec48 (liver and lymph node sinusoidal endothelial cell lectin): Validated marker for liver sinusoidal endothelial cells (LSEC).

Ptprb (VE-PTP): Enriched in LSECs and vascular endothelium.

Sepp1 (Selenoprotein P): Serves in selenium transport and has strong hepatic and LSEC expression.

* T/NK cell: H2K1 / H2D1 / Shisa5
H2K1, H2D1 (MHC class I genes): Canonically expressed on all nucleated cells but especially critical for antigen presentation in T cells and for recognition by NK cells.

Shisa5: Apoptosis modulator with broad immune function, including T cell regulation.

* Unknown: Coro1a / H3F3a / Sh3bgrl3
Coro1a (Coronin 1A): Component of the actin cytoskeleton, highly expressed in lymphocytes (especially T-cells), but also present in CNS and other tissues.

H3F3a (Histone H3.3A): Encodes a variant of histone H3, broadly expressed as a core nuclear component with no cell-type specificity.

Sh3bgrl3: Member of the SH3 domain-binding family, expressed in multiple tissues and cellular contexts but not specific to any one lineage.

In the bubble of the corroboration of the Marker gene set results with these it seems on track. All genes are specific to the cell type that they have been assigned. Unfortunetly the Unknown cluster did not express cell type specific genes that could have enabled us to discern what cell type they were.

Again, I believe that increasing the resolution of the Leiden clustering of this batch corrected data may help us parse out more of its heterogeneity.

# 10. Annotation of the batch corrected dataset with higher Leiden resolution

Since the clustering and annotation of the batch corrected dataset was not significantly better than the non batch corrected dataset annotation, I decided to try to cluster and annotate the batch corrected dataset at a higher leiden resolution and try to capture more biological heterogeneity.

For this a needed to update the marker gene set to include more cell types, since with a higher leiden resolution comes more clusters. The resolution chosen was 1.00 (up from 0.5) and the updated marker gene set was:

'Hepatocyte': ['Alb', 'Apoa1', 'G6pc'],

'LSEC': ['Pecam1', 'Stab2', 'Vwf'], 

'Stellate Cell': ['Acta2', 'Dcn', 'Lrat'],  
   
'Cholangiocyte': ['Krt19', 'Sox9', 'Epcam'], 
   
'Kupffer Cell': ['Clec4f', 'Cd68', 'Marco'], 
  
'Neutrophil': ['S100a8', 'S100a9', 'Mpo'],  
   
'B cell': ['Cd79a', 'Ms4a1'],

'CD4 T cell': ['Cd4', 'Il7r', 'Cd3d'],  
        
'CD8 T cell': ['Cd8a', 'Cd8b1', 'Cd3d'], 
        
'NK cell': ['Nkg7', 'Gzma', 'Gzmb', 'Ncr1']

<img width="2173" height="600" alt="UMAP plot for Leiden Clustering with different clustering resolutions (with batch correction) AGAIN" src="https://github.com/user-attachments/assets/1cd337bf-ed49-4ca1-8ff4-81ce341f742b" />

This was the result: 

cell_type_corrected

* Hepatocyte                      575
* Kupffer Cell                    284
* LSEC                            280
* Hepatocyte/Cholangiocyte_mix    174
* CD4/CD8/NK_mix                  163
* B cell                          139
* NK cell                          24
* Neutrophil                       17

<img width="2476" height="1235" alt="Rank graph of the top marker genes for each cell type compared to other cell types (with batch correction) at 1 00 resolution" src="https://github.com/user-attachments/assets/c5410e74-990c-4d90-9d88-c3faca4073ea" />

<img width="2265" height="800" alt="Annotated Dotplot graph of cell percentage and gene expression for the clusters (with batch correction) at 1 00 resolution" src="https://github.com/user-attachments/assets/4138d210-da28-4819-8200-8c0bb9870b70" />

Comparing the first result with the Dotplot of the Marker gene set we can see (clusters):

* B cell: Rpl18a / Cd79a / Cd79b
Cd79a and Cd79b are well-established B cell markers associated with the B-cell receptor complex and signaling, specifically indicative of B cell lineage. Rpl18a is a ribosomal protein and a housekeeping gene, less specific but expressed broadly.

* CD4/CD8/NK mix: H2-K1 / H2-D1 / Shisa5
H2-K1 and H2-D1 are MHC class I genes involved in antigen presentation, expressed in many immune cells including T cells and NK cells. Shisa5 is a regulator of apoptosis, less cell-type specific. These genes can represent a mixed immune population including CD4, CD8 T cells, and NK cells.

* Hepatocyte: Serpina1b / Serpina1a /Serpina1c
Serpina1a, Serpina1b, and Serpina1c are members of the SerpinA1 family encoding alpha-1 antitrypsin isoforms, strongly expressed in hepatocytes, confirming their hepatocyte specificity.

* Hepatocyte/Cholangiocyte mix: Gc / Vtn / Hsd17b13
Gc (group-specific component or vitamin D binding protein), Vtn (vitronectin), and Hsd17b13 (17-beta-hydroxysteroid dehydrogenase 13) are expressed in liver cells. Hsd17b13 is particularly hepatocyte-specific, but some expression in cholangiocytes may occur, consistent with a mixed population.

* Kupffer Cell: Ctss / Tmsb4x / Tyrobp
Ctss (cathepsin S), Tmsb4x (thymosin beta 4 X-linked), and Tyrobp (DAP12) are associated with macrophage lineage and Kupffer cells in the liver, confirming Kupffer cell identity.

* LSEC: Clec4g / Ptprb / Sepp1
Clec4g, Ptprb, and Sepp1 are known LSEC markers involved in endothelial and immune regulation in liver sinusoids.

* NK cell: Nkg7 / Tmsb4x / H2-D1
Nkg7 is a highly specific cytotoxic marker for NK and cytotoxic T cells; Tmsb4x is more broadly expressed but found in immune cells; H2-D1 is an MHC class I gene expressed in many immune cells. This combination appropriately includes NK cells

* Neutrophil: Tyrobp / Srgn / Malat1
This set is suitable for including neutrophil-associated cells (especially with Srgn and Tyrobp), but none of the genes are considered highly exclusive for neutrophils; Srgn is the most directly relevant, while Tyrobp overlaps with other myeloid populations and Malat1 is broadly expressed. 

Based on this we can see that the DEG analysis corroborates the marker gene set analysis.

<img width="1256" height="1095" alt="UMAP with manual cell type annotation (with batch correction) at 1 00 resolution" src="https://github.com/user-attachments/assets/6743aa96-c8e8-425f-831d-5dccc448b5e1" />

<img width="796" height="708" alt="Template clustering from tabula consortium" src="https://github.com/user-attachments/assets/75ff71e4-f0c2-4922-be8b-963b905e46fd" />

Comparing these two plots the similarity is not immediatly apparent, but if we rotate my plot it becomes stark and the results finally make some sense.

