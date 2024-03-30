# 1. Intro
> Allows for persistent storage, access, exploration, and manipulation of Cufflinks high-throughput sequencing data. In addition, provides numerous plotting functions for commonly used visualizations.
* Package: [cummeRbund](https://bioconductor.org/packages/release/bioc/html/cummeRbund.html)

## 1.1 Citation
* Goff L, Trapnell C, Kelley D (2023). cummeRbund: Analysis, exploration, manipulation, and visualization of Cufflinks high-throughput sequencing data.. [doi:10.18129/B9.bioc.cummeRbund](https://doi.org/10.18129/B9.bioc.cummeRbund), R package version 2.44.0, https://bioconductor.org/packages/cummeRbund.

# 2. Procedure
Input:
* [`run_cummeRbund.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_cummeRbund.R) - R script for running cummeRbund
* `cufflinks_4c` - cufflinks output folder when running `cufflinks_4c.sh` (4 conditions)
* `cufflinks_5c` - cufflinks output folder when running `cufflinks_5c.sh` (5 conditions)
* `cufflinks_tak` - cufflinks output folder from Tak's analysis (group version)
* `cufflinks_tak_replicates` - cufflinks output folder from Tak's analysis (separated replicates version)

|         Conditions         |       Seed WT      | Seed Plasma        | Seed Dry           | Shoot WT           | Shoot Plasma       |
|:--------------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|
|       `cufflinks_4c`       | :white_check_mark: | :white_check_mark: | :x:                | :white_check_mark: | :white_check_mark: |
|       `cufflinks_5c`       | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|       `cufflinks_tak`      | :white_check_mark: | :white_check_mark: | :x:                | :white_check_mark: | :white_check_mark: |
| `cufflinks_tak_replicates` | :white_check_mark: | :white_check_mark: | :x:                | :white_check_mark: | :white_check_mark: |

Output:
* Gene expression data
* Dendrograms

# 3. Dendrograms
This process is primarily for comparing Tak's analysis result to my analysis result.
```
dendro_4c <- cummeRbund::csDendro(cummeRbund::genes(cuff_4c))
dendro_4c <- cummeRbund::csDendro(cummeRbund::genes(cuff_4c), replicates = T)

dendro_tak <- cummeRbund::csDendro(cummeRbund::genes(cuff_tak))
dendro_tak <- cummeRbund::csDendro(cummeRbund::genes(cuff_tak), replicates = T)
```

|                      | `cufflinks_4c` | `cufflinks_tak` |
|----------------------|----------------|-----------------|
| `replicates = FALSE` | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/CufflinksDendro/CuffDendro_4c.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/CufflinksDendro/CuffDendro_tak.png) |
| `replicates = TRUE`  | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/CufflinksDendro/CuffDendro_4c_replicates.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/CufflinksDendro/CuffDendro_tak_replicates.png) |

Note that the sample ordering starts from 0 in cummeRbund, so `seed_wt_0` means `seed_wt_1`, `seed_wt_1` means `seed_wt_2`, `seed_wt_2` means `seed_wt_3`, and so on.

The dendrograms are identical.

# 4. Regulated Genes
Check [`run_cummeRbund.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_cummeRbund.R) for the actual R script getting regulated gene lists.

Up and down-regulated gene lists are stored under [`regulated_genes`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/regulated_genes) directory:
* [`CSV`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/regulated_genes/CSV) - regulated genes, log2FC & p-value in CSV format
* [`genes`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/regulated_genes/genes) - regulated gene lists
* [`genes_edited`](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/regulated_genes/genes_edited) - regulated gene lists without "v3.2" suffix

For further comparison, check the Wiki page [Record - Abandoned Tools & Pipelines Section 7. Overlap Analysis](https://github.com/lifangy6/S.bicolorRNAseq/wiki/Record-%E2%80%90-Abandoned-Tools-&-Pipelines#7-overlap-analysis).
