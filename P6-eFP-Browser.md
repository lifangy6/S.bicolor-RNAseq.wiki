# 1. Intro
Link to eFP browser: https://bar.utoronto.ca/~asher/efp_sorghum/cgi-bin/efpWeb.cgi

File organization under [eFP](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/eFP) folder:
* [`configuration`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/eFP/configuration) folder
  * [`Sorghum_Plasma.priv.xml`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/configuration/Sorghum_Plasma.priv.xml) - XML file for configuration
  * [eFP Configurator Instructions.pdf](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/configuration/eFP%20Configurator%20Instructions.pdf)
  * [`sample_description.xlsx`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/configuration/sample_description.xlsx) - sample description table for configuration and record
* [`image`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/eFP/image) folder
  * [Data and image guide for eFP Browers and ePlant.pdf](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/image/Data%20and%20image%20guide%20for%20eFP%20Browers%20and%20ePlant.pdf)
  * eFP images...
* [`tpm`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/eFP/tpm) folder
  * [`Sbicolor_TPM.tsv`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/Sbicolor_TPM.tsv) - TPM values for eFP browser
  * [`databased_dry_seed_mean_tpm.txt`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/databased_dry_seed_mean_tpm.txt)
  * [`databased_dry_seed_tpm.txt`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/databased_dry_seed_tpm.txt)
  * [`databased_tpm.rds`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/databased_tpm.rds)
  * [`run_TPM.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/run_TPM.R) - R script for calculating TPM and correlation analysis


# 2. Image
* Tool: [GIMP](https://www.gimp.org/)

![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/image/Sbicolor_eFP_v3.0.png)

# 3. TPM
> TPM stands for transcript per million, and the sum of all TPM values is the same in all samples, such that a TPM value represents a relative expression level that, in principle, should be comparable between samples.

The TPM calculation function is based on the formula of [RPKM, FPKM and TPM, clearly explained](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/).
```
#' Calculate TPM values from raw counts and gene length
#' 
#' https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/
#' 
#' @param counts The matrix of raw count data, where rows represent genes and 
#' columns represent samples.
#' @param len A numeric vector of gene lengths corresponding to each gene.
#' @return A matrix of TPM values, with genes in rows and samples in columns.
run_TPM <- function(counts, len) {
  # Divide counts by gene length
  x <- counts / (len / 1000)
  
  # Calculate scale factor
  scale_factor <- colSums(counts) / 1e6
  
  # Calculate TPM values
  tpm <- x / scale_factor
  
  return(tpm)
}
```

## 3.1 Correlation Analysis
I performed a correlation analysis between my calculated TPM values and databased TPM values from the eFP browser. Only dry seed samples' TPM values are extracted and examined.

Databased TPM values:
* [`databased_dry_seed_mean_tpm.txt`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/databased_dry_seed_mean_tpm.txt) - mean of 3 dry seed samples' TPM values
* [`databased_dry_seed_tpm.txt`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/databased_dry_seed_tpm.txt) - 3 dry seed samples' TPM values

### 3.1.1 Approach 1
The TPM values are calculated with all raw counts (34,128 genes) and subsetted to 28,487 identical genes for comparing to the databased TPMs.
```
# APPROACH 1: Calculate then Subset
set1_tpm <- run_TPM(raw_counts_edit, fc_result$annotation$Length)
set1_tpm <- as.data.frame(set1_tpm)
set1_tpm <- set1_tpm[rownames(databased_tpm), , drop = FALSE][, 1:3]
set1_tpm$raw_mean_tpm <- rowMeans(set1_tpm)

cm1 <- cor(databased_tpm, set1_tpm)
```

The correlation matrix of approach 1:
```
> print(cm1)
           seed_dry_1 seed_dry_2 seed_dry_3 raw_mean_tpm
seed_dry_1  0.3186081  0.5339171  0.8097617    0.4759346
seed_dry_2  0.2857131  0.4978134  0.7594647    0.4370758
seed_dry_3  0.2968614  0.5156277  0.7826203    0.4524524
mean_tpm    0.3015503  0.5180233  0.7873856    0.4570374
```
Approach 1's correlation coefficients are generally weak (<0.5). The approach must be corrected since the number of genes in the gene list affects the scale factor. The subsection should be done first, followed by the TPM calculation.


### 3.1.2 Approach 2
In this approach, the raw counts are first subsetted (34,128 genes -> 28,487 genes), and then TPM is calculated.
```
# APPROACH 2: Subset then calculate
set2_tpm <- raw_counts_edit[, 1:3]
set2_tpm <- as.data.frame(set2_tpm)
set2_gene_length <- fc_result$annotation[, c(1, 6)]
rownames(set2_gene_length) <- sub("\\.v3\\.2$", "", set2_gene_length[, 1])
set2_gene_length <- set2_gene_length[rownames(databased_tpm), , drop = FALSE]
set2_tpm <- run_TPM(set2_tpm[rownames(databased_tpm), , drop = FALSE], set2_gene_length$Length)
set2_tpm <- cbind(set2_tpm, raw_mean_tpm = rowMeans(set2_tpm))

cm2 <- cor(databased_tpm, set2_tpm)
```
The correlation matrix of approach 2:
```
> print(cm2)
           seed_dry_1 seed_dry_2 seed_dry_3 raw_mean_tpm
seed_dry_1  0.4727575  0.7004107  0.6239509    0.5835216
seed_dry_2  0.4454606  0.5999054  0.5907098    0.5382778
seed_dry_3  0.4545060  0.6341419  0.6052764    0.5545648
mean_tpm    0.4595816  0.6469780  0.6093586    0.5611167
```
Approach 2's correlation coefficients slightly increased but are still weak (~0.5). So, scatter plots are generated for outlier check:

![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/correlation_approach2_scatter1_label.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/correlation_approach2_scatter2_label.png)
:-------------------------:|:-------------------------:
![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/correlation_approach2_scatter3_label.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/eFP/tpm/correlation_approach2_scatter4_label.png)

There's an obvious outlier that should be removed. The outlier is gene "Sobic.K044407".

### 3.1.3 Approach 3
In this approach, first, remove the outlier, then subset and calculate TPM.
```
# APPROACH 3: Remove outlier then subset then calculation
set3 <- raw_counts_edit[, 1:3]
set3 <- as.data.frame(set3)
set3_gene_length <- fc_result$annotation[, c(1, 6)]
rownames(set3_gene_length) <- sub("\\.v3\\.2$", "", set3_gene_length[, 1])
set3_gene_length <- set3_gene_length[rownames(databased_tpm), , drop = FALSE]

# Remove an obvious outlier
outlier_code <- "Sobic.K044407"
set3_databased_tpm <- databased_tpm[rownames(databased_tpm) != outlier_code, ]
set3_gene_length <- set3_gene_length[rownames(set3_gene_length) != outlier_code, ]
set3 <- set3[rownames(set3) != outlier_code, ]

# Run TPM calculation
set3_tpm <- run_TPM(set3[rownames(set3_databased_tpm), , drop = FALSE], set3_gene_length$Length)
set3_tpm <- cbind(set3_tpm, raw_mean_tpm = rowMeans(set3_tpm))

cm3 <- cor(set3_databased_tpm, set3_tpm)
```
The correlation matrix of approach 3:
```
> print(cm3)
           seed_dry_1 seed_dry_2 seed_dry_3 raw_mean_tpm
seed_dry_1  0.9053431  0.9104441  0.8561029    0.9101076
seed_dry_2  0.8524849  0.8229024  0.7690464    0.8346996
seed_dry_3  0.8700211  0.8568043  0.8022809    0.8624846
mean_tpm    0.8797852  0.8668061  0.8122952    0.8726687
```
Approach 3's correlation coefficients are all above 0.8.
