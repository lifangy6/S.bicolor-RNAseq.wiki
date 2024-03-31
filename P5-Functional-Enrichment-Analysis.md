# 1. g:Profiler - g:GOSt
> g:GOSt performs functional enrichment analysis, also known as over-representation analysis (ORA) or gene set enrichment analysis, on input gene list. It maps genes to known functional information sources and detects statistically significantly enriched terms.
* Website: [g:GOSt](https://biit.cs.ut.ee/gprofiler/gost)
* Paper: [g:Profiler—a web-based toolset for functional profiling of gene lists from large-scale experiments](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1933153/)

## 1.1 SorGSD ID Conversion
> SorGSD is a comprehensive database of sorghum genomic variations (SNPs and INDELs) of 289 accessions, phenotypes, practical tools, resources and critical references.

g:Profiler does not take SOBIC gene IDs, so SOBIC gene IDs need to be converted into UniProt IDs first. SorGSD does this.

* Website: [SorGSD ID Conversion](https://ngdc.cncb.ac.cn/sorgsd/geneconversion)
* R script: [`run_SorGSD.R`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/r/run_SorGSD.R)

Converted UniProt gene IDs is saved under `S.bicolorRNAseq/data/enrichment/gProfiler/` directory:
* [`DESeq2_seed_wt_plasma_up_genes_converted.txt`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/data/enrichment/gProfiler/DESeq2_seed_wt_plasma_up_genes_converted.txt)
* [`DESeq2_seed_wt_plasma_down_genes_converted.txt`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/data/enrichment/gProfiler/DESeq2_seed_wt_plasma_down_genes_converted.txt)

## 1.2 Up-regulated
Up Shotlink: https://biit.cs.ut.ee/gplink/l/ReA84uuITT

![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/gProfiler/gProfiler_seed_wt_plasma_up.png)

## 1.3 Down-regulated
Down Shotlink: https://biit.cs.ut.ee/gplink/l/hruBecuzQT

![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/gProfiler/gProfiler_seed_wt_plasma_down.png)

# 2. agriGO
> AgriGO v2.0 is a web-based tool and database for gene ontology analyses. It specifically focuses on agricultural species and is user-friendly. AgriGO v2.0 is designed to provide deep support to the agricultural community in the realm of ontology analyses.

* Website: [agriGO v2](http://systemsbiology.cau.edu.cn/agriGOv2/)
* [Sorghum bicolor Singular Enrichment Analysis (SEA)](http://systemsbiology.cau.edu.cn/agriGOv2/specises_analysis.php?SpeciseID=21&latin=Sorghum_bicolor)

agriGO GO terms are stored as below:
* [`agriGO_seed_wt_plasma_down_GO.txt`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/data/enrichment/agriGO/agriGO_seed_wt_plasma_down_GO.txt)
* [`agriGO_seed_wt_plasma_up_GO.txt`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/data/enrichment/agriGO/agriGO_seed_wt_plasma_up_GO.txt)


agriGO legend:

![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/agriGO/agriGO_significant_levels_and_arrow_types.png)

## 2.1 Up-regulated
Temporary Job ID: 319793778.1 (likely expired after 2024/04/10)

| Category | Graphical Result |
|:---:|:---:|
| Biological Process | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/agriGO/agriGO_seed_wt_plasma_up_BP.png) |
| Cellular Component | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/agriGO/agriGO_seed_wt_plasma_up_CC.png) |
| Molecular Function | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/agriGO/agriGO_seed_wt_plasma_up_MF.png) |


## 2.2 Down-regulated
Temporary Job ID: 909237963.1 (likely expired after 2024/04/10)

| Category | Graphical Result |
|:---:|:---:|
| Biological Process | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/agriGO/agriGO_seed_wt_plasma_down_BP.png) |
| Cellular Component | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/agriGO/agriGO_seed_wt_plasma_down_CC.png) |
| Molecular Function | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/agriGO/agriGO_seed_wt_plasma_down_MF.png) |

# 3. PlantRegMap
* Website: [GO Term Enrichment](https://plantregmap.gao-lab.org/go.php)

Advanced:
* Aspect: :white_check_mark: Biological Process(P)        :white_check_mark: Molecular Function(F)        :white_check_mark: Cellular Component(C)
* Threshold: p-value ≤ 0.05
* Number of top significant nodes to be shown: 10
* Figure format: PNG

PlantRegMap Go terms result are stored in [PlantRegMap](https://github.com/lifangy6/S.bicolorRNAseq/tree/main/data/enrichment/PlantRegMap) folder.

## 3.1 Up-regulated

| Category | Ontology Structure | Histogram |
|:---:|:---:|:---:|
| Biological Process | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_up_ontology_BP.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_up_histogram_BP.png) |
| Cellular Component | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_up_ontology_CC.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_up_histogram_CC.png) |
| Molecular Function | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_up_ontology_MF.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_up_histogram_MF.png) |

## 3.2 Down-regulated

| Category | Ontology Structure | Histogram |
|:---:|:---:|:---:|
| Biological Process | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_down_ontology_BP.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_down_histogram_BP.png) |
| Cellular Component | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_down_ontology_CC.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_down_histogram_CC.png) |
| Molecular Function | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_down_ontology_MF.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/PlantRegMap/PlantRegMap_seed_wt_plasma_down_histogram_MF.png) |