# 1. Intro
> Estimate variance-mean dependence in count data from high-throughput sequencing assays and test for differential expression based on a model using the negative binomial distribution.
* Package: [Bioconductor - DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)


## 1.1 Citation
* Love MI, Huber W, Anders S (2014). “Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2.” Genome Biology, 15, 550. [doi:10.1186/s13059-014-0550-8](https://doi.org/10.1186/s13059-014-0550-8).

## 1.2 Tutorials & Helpful Websites

* [Introduction to DGE - ARCHIVED](https://hbctraining.github.io/DGE_workshop/lessons/05_DGE_DESeq2_analysis2.html)
* [Analyzing RNA-seq data with DESeq2](https://www.bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)

# 2. Procedure
* Check [`run_DESeq2.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_DESeq2.R) for the actual R script running DESeq2.
* Check [`run_DESeq2_regulated_genes.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_DESeq2_regulated_genes.R) for the actual R script getting regulated genes.

Input:
* `raw_counts.rds` - raw counts produced from featureCounts

Output:
* `dds.rds` - DESeq2DataSet object
* Up and down-regulated gene lists

# 3. MA Plots
> MA plots are commonly used to represent log fold-change versus mean expression between two treatments. This is visually displayed as a scatter plot with base-2 log fold-change along the y-axis and normalized mean expression along the x-axis.

Check [`run_MAPlots.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_MAPlots.R) for the actual R script making MA plots.

| Seed WT vs. Dry | Seed WT vs. Plasma | Shoot WT vs. Plasma |
|:---:|:---:|:---:|
![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/MAPlot/MA_DESeq2_seed_wt_dry.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/MAPlot/MA_DESeq2_seed_wt_plasma.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/MAPlot/MA_DESeq2_shoot_wt_plasma.png)

* **Horizontal line at A=0**: This line represents genes with no change in expression levels between the compared conditions or groups. Points lying along this line have similar expression levels in both conditions.
* **Points**: Each point on the plot corresponds to a gene. Genes with significant changes in expression levels between conditions typically stand out as points that deviate from the center line (horizontal line at A=0).
* **Grey Points**: Grey points typically represent genes that are not statistically significant in terms of differential expression between the compared conditions or groups. These genes may not meet the specified thresholds for significance, such as adjusted p-value or fold change cutoffs. They are included in the plot to provide context and show the overall distribution of gene expression levels.
* **Blue Points**: Blue points, on the other hand, are used to highlight genes that are deemed statistically significant for differential expression. Blue points stand out from the grey background to draw attention to genes with potentially biologically meaningful changes in expression levels between conditions.

In comparing seed wild type (WT) and seed dry conditions, blue points indicate genes with significant differential expression. Similarly, in comparing seed WT and seed plasma conditions, blue points highlight genes showing significant differences in expression levels.

However, when comparing shoot WT with shoot plasma conditions, there are no blue points present. This absence suggests that there are no genes showing statistically significant differential expression between the two conditions in this comparison.

# 4. Volcano Plots
> A volcano plot is constructed by plotting the negative logarithm of the p value on the y-axis (usually base 10). This results in data points with low p values (highly significant) appearing toward the top of the plot. The x-axis is the logarithm of the fold change between the two conditions.

Check [`run_VolcanoPlots.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_VolcanoPlots.R) for the actual R script making volcano plots.

| Seed WT vs. Dry | Seed WT vs. Plasma | Shoot WT vs. Plasma |
|:---:|:---:|:---:|
![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/VolcanoPlot/Volcano_DESeq2_seed_wt_dry.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/VolcanoPlot/Volcano_DESeq2_seed_wt_plasma.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/VolcanoPlot/Volcano_DESeq2_shoot_wt_plasma.png)

* **Black Points**: Statistically insignificant change in differential gene expression
* **Blue Points**: Statistically significant change in differential gene expression
* **Red Points**: Positive/Negative change in gene expression compared to control with log2 fold change threshold of +1/-1

# 5. PCA
> Principal component analysis, or PCA, is a statistical procedure that allows you to summarize the information content in large data tables by means of a smaller set of “summary indices” that can be more easily visualized and analyzed.

Check [`run_PCA.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_PCA.R) for the actual R script running PCA. 

| 4 Conditions (2D) | 5 Conditions (2D) |
|:---:|:---:|
![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PCA/PCA_DESeq2_normalized_counts_4c.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PCA/PCA_DESeq2_normalized_counts_5c.png) |
| Note | **5 Conditions (3D)** |
[`run_PCA.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_PCA.R) includes code that enables the display of an interactive 3D PCA plot. | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PCA/PCA_DESeq2_normalized_counts_3d.png)

The PCA plots reveal distinct clustering patterns: samples from the seed dry, seed weight, and seed plasma conditions form three separate clusters, while samples from the shoot weight and shoot plasma conditions cluster together as a single group.


# 6. Differential Gene Expression

## 6.1 Up & Down-regulated Genes
Check [`run_DESeq2_regulated_genes.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_DESeq2_regulated_genes.R) for the actual R script getting regulated gene lists.

Up and down-regulated gene lists are stored under [`regulated_genes`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/regulated_genes) directory:
* [`CSV`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/regulated_genes/CSV) - regulated genes, log2FC & p-value in CSV format
* [`genes`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/regulated_genes/genes) - regulated gene lists
* [`genes_edited`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/regulated_genes/genes_edited) - regulated gene lists without "v3.2" suffix

## 6.2 Overlap Analysis

### 6.2.1 DeepVenn

* [DeepVenn](https://www.deepvenn.com/) - Create Area-Proportional Venn Diagrams Using the Deep Learning Framework Tensorflow.js

|             | Overlap of DESeq2 and Cufflinks DEGs | Overlap of My and Tak's Cufflinks DEGs |
|:-----------:|:------------------------------------:|:--------------------------------------:|
|     All     | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20DESeq2%20and%20Cufflinks%20DEGs%20with%20all.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20My%20and%20Tak's%20Cufflinks%20DEGs%20with%20all.png)                                |
|  Name-only  |![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20DESeq2%20and%20Cufflinks%20DEGs%20with%20name.png)|  ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20My%20and%20Tak's%20Cufflinks%20DEGs%20with%20name.png)                                      |
| Number-only |![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20DESeq2%20and%20Cufflinks%20DEGs%20with%20number.png)| ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20My%20and%20Tak's%20Cufflinks%20DEGs%20with%20number.png)                                      |
| Note | The majority of DEGs identified by DESeq2 and Cufflinks show significant overlap. | The DEG sets from both My and Tak's Cufflinks exhibit extensive overlap. |


|  | Overlap of DESeq2 DEGs | Note |
|:---:|:---:|:---:|
| All | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20DESeq2%20DEGs%20with%20all.png) | Significant overlap exists among differentially expressed genes (DEGs) between seed WT/Plasma and seed WT/Dry conditions. |


### 6.2.2 UpsetR
> Creates visualizations of intersecting sets using a novel matrix design, along with visualizations of several common set, element and attribute related tasks [(Conway 2017)](https://doi.org/10.1093%2Fbioinformatics%2Fbtx364).

* UpsetR CRAN package: https://cran.r-project.org/web/packages/UpSetR/index.html
* Basic Usage Tutorial: https://cran.r-project.org/web/packages/UpSetR/vignettes/basic.usage.html

Check [`run_UpsetR.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_UpsetR.R) for the actual R script making UpsetR figures.

| UpsetR Figures | Caption |
|:---:|:---:|
| ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/UpsetR/upsetr_all.png) | UpsetR figure including all 14 sets (6 from DESeq2, 4 from My Cufflinks, 4 from Tak's Cufflinks) |
| ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/UpsetR/upsetr_deseq2.png) | UpsetR figure including only 6 sets from DESeq2 |

Debugging website (just for the record):
* https://stackoverflow.com/questions/23666611/error-in-data-frame-undefined-columns-selected
* https://stackoverflow.com/questions/75871892/error-in-start-colend-col-argument-of-length-0-upsetr
* https://stackoverflow.com/questions/62295398/trying-to-plot-upsetr-and-getting-an-error
