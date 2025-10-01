Possible process suggested by chagpt:

A — Which Tabula Muris Senis data to use

Droplet (10x-like, 3′ bias): great for cell clustering, senescent cell detection via marker signatures, and per-cell RBP expression. Not suitable for full-length transcript fidelity (3′ only).

FACS / Smart-seq2 (full-length): lower cell numbers, full transcript coverage — best for evaluating transcript integrity, splice isoforms, mismatch/error rates, transcript completeness.

Bulk: depends on availability for certain tissues/timepoints — useful for validation/pseudobulk.

Use both: identify senescent populations with droplet (large N), then dig into fidelity with Smart-seq2 FACS data where available.

_avaliar o coverage entre as duas tecnicas_

B — UPPMAX practical options (download vs stream)

Recommended: download only the tissues/timepoints you need into /proj/uppmax2025-3-3/nobackup/TabulaMurisSenis_subset/.

Streaming: aws s3 cp --no-sign-request s3://czb-tabula-muris-senis/<path> - | zcat | tool — good for quick tests, not for heavy analysis.

C — Resource & storage recommendations (UPPMAX)

Put raw/derived data in /proj/uppmax2025-3-3/nobackup/ (temporary project space).

For droplet per tissue: estimate tens to a few hundred GB. For FACS/Smart-seq: smaller per sample but full-length BAMs can still be big.

For heavy jobs (alignment/quantification) use core or node partitions depending on memory/threads required.

--------------

selecionar um orgao - liver

selectionar uma tecnica - smartseq2

correr pipelinne tradicional - scanpy

https://scanpy.readthedocs.io/en/stable/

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


