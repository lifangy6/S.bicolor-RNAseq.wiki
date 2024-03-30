# 1. Imbibied Seeds & Replanted Shoots


## 1.1 Imbibied Seeds

| Seed Imbibition                           |                                                   |
|-------------------------------------------|---------------------------------------------------|
| Number of seeds                           | 10 seeds/bed                                      |
| Bed composition                           | paper pulp 1.2 g + water 2.7 mL in a polymer dish |
| Light control                             | 16 hours ON / 8 hours OFF                         |
| Photosynthetic photon flux density (PPFD) | 100 μmol m<sup>-2</sup> s<sup>-1</sup>            |
| Temperature                               | 28°C                                              |

## 1.2 Replanted Shoots

| Growth in Pod                             |                                                                                                     |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Pod size                                  | φ70mm                                                                                               |
| Number of seeds                           | 1 seed /pod                                                                                         |
| Soil composition                          | Culture soil (Sakata Super Mix, Sakata Seed Co., Tokyo, Japan): Vermiculite mixed at a ratio of 2:1 |
| Nutrient                                  | 1000-fold diluted HYPONEX 3L added to soil 6 L                                                      |
| Light control                             | 16 hours ON/ 8 hours OFF                                                                            |
| Photosynthetic photon flux density (PPFD) | 80 μmol m<sup>-2</sup> s<sup>-1</sup>                                                               |
| Temperature                               | 28°C                                                                                                |


## 1.3 Sampling Timeline

|               |                                                                                                |
|---------------|------------------------------------------------------------------------------------------------|
| June 29, 2022 | Seeding                                                                                        |
| June 30, 2022 | Sampling for 1-day imbibed seed RNAseq (3 seeds/condition x 3 replicates x 2 conditions)       |
| July 4, 2022  | Replant into pod                                                                               |
| July 28, 2022 | Sampling for 4th-week plant body RNAseq (1 individual/condition x 3 replicates x 2 conditions) |

## 1.4 Sequencing
| Samples       | Number of Replicates  |
|---------------|------------------------------------------------------------------------------------------------|
| Wild-type seeds | 3                                                                                        |
| Plasma-treated seeds | 3       |
| Wild-type shoots  | 3                                                                     |
| Plasma-treated shoots | 3 |

Sequencing Technology:
* Utilized DNBSEQ Technology platform
* Adopted a paired-end sequencing strategy

Raw data (FASTQ files) migrated to the supercomputer at the SciNet HPC Consortium using the Globus platform.

## 1.5 Quality Control - FastQC
> A quality control tool for high throughput sequence data. FastQC aims to provide a simple way to do some quality control checks on raw sequence data coming from high throughput sequencing pipelines. It provides a modular set of analyses which you can use to give a quick impression of whether your data has any problems of which you should be aware before doing any further analysis.

* FastQC website: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/QualityControl/FastQC_report.PNG)


# 2. Dry Seeds
* Study: Gene expression analysis of Sorghum bicolor BTx623
* [Seed reads from developmental atlas](https://www.ncbi.nlm.nih.gov/sra?term=(seed)%20AND%20SRA558539)

| Accession   | Sample             | Run        | # of Spots | # of Bases | Size  | GC Content | Published  |
|------------|--------------------|------------|------------|------------|-------|------------|------------|
| [SRX2775026](https://www.ncbi.nlm.nih.gov/sra/SRX2775026[accn]) | seed dry - 033-H01 | [SRR5493920](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR5493920) | 26.7M | 8.1G       | 3.3Gb | 49% | 2017-05-02 |
| [SRX2775034](https://www.ncbi.nlm.nih.gov/sra/SRX2775034[accn]) | seed dry - 033-H02 | [SRR5493928](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR5493928) | 15.1M | 4.6G       | 1.8Gb | 47.7% | 2017-05-02 |
| [SRX2775039](https://www.ncbi.nlm.nih.gov/sra/SRX2775039[accn]) | seed dry - 033-H03 | [SRR5493933](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR5493933) | 24.2M | 7.3G       | 2.9Gb | 49.3% | 2017-05-02 |


## 2.1 SRA Toolkit Downloading
Use `prefetch` to download a run, in this case over *https*:
```
$ prefetch SRR000001

2016-12-01T15:51:52 prefetch.2.8.0: 1) Downloading 'SRR000001'...
2016-12-01T15:51:52 prefetch.2.8.0:  Downloading via http...
2016-12-01T15:52:22 prefetch.2.8.0: 1) 'SRR000001' was downloaded successfully
```

Use `fastq-dump` to convert file to FASTQ:
```
$ fastq-dump SRR000001

Read 470985 spots for SRR000001
Written 470985 spots for SRR000001
```

Use `fastq-dump` to convert and split paired-end FASTQ files:
```
$ fastq-dump --split-files SRR000001
```



# 3. Phytozome

## 3.1 Data Files from Phytozome

Check [Phytozome S.bicolor v3.1.1](https://phytozome-next.jgi.doe.gov/info/Sbicolor_v3_1_1) website's *download* button for the following files:
* `Sbicolor_454_v3.1.1.readme.txt`
* `Sbicolor_454_v3.1.1.gene_exons.gff3.gz`>`Sbicolor_annotations.gtf` - GFF3 format representation of all mRNA sequences as above, but with exon subfeatures. Genomic coordinates are relative to the reference sequence in column 1
* `Sbicolor_454_v3.0.1.fa.gz`>`Sbicolor_reference.fa` - Nucleotide FASTA format of the current genomic assembly

## 3.2 GFF3 to GTF
Load modules:
```
module load NiaEnv/2019b
module load cufflinks/2.2.1
```
Decompress and convert GFF3 to GTF:
```
zcat Sbicolor_454_v3.1.1.gene_exons.gff3.gz | gffread - -T -o Sbicolor_annotations.gtf
```
The module `cufflinks` and its function `gffread` convert GFF3 to GTF. `zcat` is needed for decompression before conversion. This process is used as a bash script exercise, which can also be done by terminal commands. I suggest using terminal commands to do tasks under 10 minutes; otherwise, the server might kill them.

```
#!/bin/bash

#SBATCH --job-name conversion_job
#SBATCH --time=1:00:00
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=40
#SBATCH --output=conversion_output_%j.out

cd $SLURM_SUBMIT_DIR

# Loading modules needed
module load NiaEnv/2019b
module load cufflinks/2.2.1

# Assigning filenames
INPUT_GFF3_FILE="Sbicolor_454_v3.1.1.gene_exons.gff3.gz"
OUTPUT_GTF_FILE="Sbicolor_v3.1.1_gene_exons_annotations.gtf"

# Decompress and convert
zcat $INPUT_GFF3_FILE | gffread - -T -o $OUTPUT_GTF_FILE
```