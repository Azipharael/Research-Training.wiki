1. Preprocessing: Step 1 in Code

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

2. QC: Step 2 in Code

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

3. Doublet Detection: Step 3 in Code

The tutorial says: "We can remove doublets by either filtering out the cells called as doublets, or waiting until we’ve done a clustering pass and filtering out any clusters with high doublet scores."

Since my batch effects were minor but relevant it is recommended to do a doublet detection and possible removal before batch correction since leaving them until after a first clustering pass may create clusters where doublets dominate. And since the amount of possible doublets is smaller than it would be if the differences observed in the QC plot comparisons there is more of missidentifying doublets, in comparison in that case to missidentifying real cells mixed in with the large amount of doublets.

<img width="2889" height="2337" alt="Histogram of doublet predicted score for blue batch" src="https://github.com/user-attachments/assets/d456d963-f4d2-4f1e-b19f-a97d8e46119a" />

<img width="2943" height="1944" alt="Histogram of doublet predicted score for orange batch" src="https://github.com/user-attachments/assets/1780f719-2a59-4960-a466-41dff86da049" />

These are the histograms that show cells based on doublet predicted score per batch. The output of the actual number of boolean values is 4 predicted doublets in the first (blue batch) and 19 for the second (orange) batch. This is in line with the interpretations of the distributions of the violin and scatter plots that saw a higher overall average unique gene counts and total gene counts per cell in the second batch. Since these are small numbers of cells I will remove them from the dataset to improve clustering downstream.

4. Normalization: Step 4 in Code

Here I normalized the data based on the metric suggested by the ScanPy tutorial of median count depth with log1p transformation.

After checking we can see this output:

obs: shows all cell-level metadata including:

batch → still available for coloring or batch correction

doublet_score & predicted_doublet → doublet info retained

QC metrics (n_genes, n_counts)

layers: 'counts'
✅ Raw counts are saved in adata.layers["counts"] for reference.

uns: includes 'log1p' → log-transformed normalized data is stored here.

5. Feature Selection: Step 5 in Code

Here I want to reduce the dimensionality of the dataset and only include the most informative genes. To identify genes that exhibit high cell-to-cell variability, as these are more likely to be biologically significant and useful for distinguishing different cell types and states.

The result of the output was the selection of 2000, as instructed by the tutorial, highly variable genes (HGV) and the remaining difference of non HGVs.

<img width="1280" height="480" alt="Scatter plot of Highly Variable Genes (HGV) normalized and not normalized" src="https://github.com/user-attachments/assets/f61af329-1cab-4bb0-868b-8a93cb2f256c" />

The left plot (NOT NORMALIZED) shows in the x-axis the average expression level of each gene across all cells and in the y-axis the variability of each gene's expression. Dispersion is a measure of how much the gene's expression varies from its mean value. Typically, genes with higher mean expression tend to have lower dispersion (less variability relative to their mean), which is the trend followed by the grey points ("other genes"). The genes identified as "highly variable genes" (HVGs), marked in black, are those that deviate significantly from this expected trend. They show a higher dispersion than other genes with a similar mean expression level. This indicates that their variability is not just a consequence of their expression level but is likely driven by underlying biological processes.

The right plot (NORMALIZED), where the dispersion values have been standardized. This normalization process typically involves fitting a model to the mean-dispersion trend observed and then calculating a z-score or a residual (difference between the actual point and the model fitted point) for each gene.

What this means: The "highly variable genes" (black dots) are now clearly identifiable as the points with high positive normalized dispersion scores. This plot confirms that the selection has successfully captured genes with variability that is statistically significant above the technical noise and the expected biological variance.

6. Dimensionality Reduction: Step 6.1 in Code (before batch correction)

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

7. Batch Correction: Step 7 in Code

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

8. Clustering: Step 8 in Code

First I will do the clustering based on the Leiden graph clustering method recommended by ScanPy, on the dataset before the batch correction.

<img width="640" height="480" alt="UMAP plot of Leiden clusters before correction" src="https://github.com/user-attachments/assets/a5a1da8f-9f96-428c-befc-aeecc71d42b1" />

Here in the first graph we have a central concentration of clusters that are heavily intermingled, and poorly defined, meaning that they are not necessarily together. These clusters are likely representations of the batch separation instead of true biological heterogeneity.

Now I will do the clustering after the batch correction, to give a definitive answer on the need for a batch correction in our data.

<img width="640" height="480" alt="UMAP plot of Leiden clusters" src="https://github.com/user-attachments/assets/6ae234cc-ca6b-40f1-8e4a-99f684bb9957" />

Here in the second graph we can see that the clusters have a much better definition with more spacing. It is much less likely that these clusters represent the batch variation.
