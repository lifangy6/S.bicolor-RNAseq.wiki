# 1. Intro
> HISAT2 is a fast and sensitive alignment program for mapping next-generation sequencing reads (both DNA and RNA) to a population of human genomes as well as to a single reference genome.

* [HISAT2 GitHub Page](https://daehwankimlab.github.io/hisat2/)
* [HISAT2 Manual](https://daehwankimlab.github.io/hisat2/manual/)

# 2. Procedure
Required files (input) in the executing folder:
* [`hisat.sh`](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/bash/hisat2.sh) - bash script for running HISAT2
* `Sbicolor_reference.fa` - species reference file in FASTA format
* `Sbicolor_annotations.gtf` - species annotation file in GTF format
* `fastq_files` - FASTQ files of all paired-end reads


Output:
* `splice_sites.txt` - generated HISAT2 splice site format
* `exons.txt` - generated HISAT2 exon format
* `sam_files` - aligned reads in SAM format
* `bam_files` - aligned and sorted reads in BAM format

## 2.1 Convert GTF
Convert GTF to HISAT2's known-splice-site format:
```
hisat2_extract_splice_sites.py Sbicolor_annotations.gtf > splice_sites.txt
hisat2_extract_exons.py Sbicolor_annotations.gtf > exons.txt
```

## 2.2 Build Index
Build the HISAT2 index:
```
hisat2-build -p 8 --ss splice_sites.txt --exon exons.txt Sbicolor_reference.fa Sbicolor_index
```
This produce 8 `Sbicolor_index.*.ht2` index files that can be repeatedly used for HISAT2.

## 2.3 Run HISAT2
Align RNA-seq reads using HISAT2 (paired-end):
```
# Loop through FASTQ files in the directory
for fq_file in "$FASTQ_DIR"/*_1.fq; do
    # Extract file name without extension and remove the "_1" suffix
    file_name=$(basename "$fq_file" _1.fq)
    # Align reads and save output SAM file to the output directory
    hisat2 -p 8 --phred33 -x Sbicolor_index -1 "$fq_file" -2 "${fq_file/_1/_2}" -S "$OUTPUT_DIR/${file_name}.sam"
done
```
* `-p` - # of threads
* `--phred33` - input qualities are ASCII chars equal to the [Phred quality](http://en.wikipedia.org/wiki/Phred_quality_score) plus 33. This is also called the “Phred+33” encoding, which is used by the very latest Illumina pipelines.
* `-x` - Index
* `-1` & `-2` - read 1 & read 2 for paired-end reads
* `-S` - output sam files

Running & debugging:
* If set `nodes=1`, one sample mapping takes > 1 hr (killed by 1hr time limit)
* If set `nodes=8` (as mentioned in the paper's protocol), one sample mapping takes < 20 mins (17:50). SciNet can take a maximum of 20 nodes, so the process might be faster if I use up all the nodes, but more nodes might lead to a long queueing time.
* Tag `--phred` in function `hisat2` is used for specifying the Phred format of the reads.
* 15 SAM files are produced, one for each sample.

## 2.4 SAM to BAM
Convert SAM files to BAM files and sort them:
```
module load NiaEnv/2019b
module load samtools/1.13

for sam_file in "$OUTPUT_DIR"/*.sam; do
    # Extract file name without extension
    file_name=$(basename "$sam_file" .sam)
    # Convert SAM to BAM
    samtools view -@ 8 -b -o "$BAM_DIR/${file_name}_unsorted.bam" "$sam_file"
    # Sort BAM file
    samtools sort -@ 8 -o "$BAM_DIR/${file_name}.bam" "$BAM_DIR/${file_name}_unsorted.bam"
    # Optional: Remove the unsorted BAM file to save space
    rm "$BAM_DIR/${file_name}_unsorted.bam"
done
```
* As mentioned in the [paper](https://www.nature.com/articles/nprot.2016.095), samtools with version 1.3 or newer can convert .sam to .bam in a single step. 
* Version 1.2.1 and older need to first convert .sam to binary .bam then sort.
* One `samtools` command takes 3-5 minutes, so it can be run in the terminal.
* Note that multiple temporary BAM files will be created under the executing directory.
* As a result, 15 BAM files are converted and saved under the `bam_files` directory, and ready for the next step of processing.

Indexing:
```
samtools index seed_plasma_1.bam
# seed_plasma_1.bam.bai

samtools faidx Sbicolor_reference.fa
# Sbicolor_reference.fa.fai
```

# 3. IGV
* Integrative Genomics Viewer website: https://igv.org/

Note that this part is generated with the old HISAT2 result with 4 conditions.

## 3.1 Abscisic acid 8’-hydroxylase
| Sobic.004G268700 | Caption |
|:---:|:---:|
| ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/IGV/Sobic.004G268700.png) | Expression of Sobic.004G268700, a gene similar to Abscisic acid 8'-hydroxylase 1. Noticeable elevated expression in plasma-treated seed samples (dark blue) compared to control seed samples (light blue). Minimal expression observed in both plant sample categories (dark red and light red) |

**Interpretation and Implications**: Abscisic acid 8’-hydroxylase is a crucial enzyme that facilitates the degradation of the essential plant hormone - abscisic acid (ABA). ABA is central to various plant physiological processes, primarily focusing on stress responses and seed dormancy. The pronounced expression in plasma-treated seed samples suggests potential modifications in these processes. Elevated levels of ABA 8’-hydroxylase indicate increased ABA catabolism, possibly leading to decreased ABA levels. This suggests that the plasma treatment might have an influence on processes such as seed germination and stress response. The reduced but evident expression in plant samples signifies that the gene, while being more active in seeds, especially under plasma treatment, still holds relevance in other parts of the plant (Cutler et al. 1997; Krochko et al. 1998).

## 3.2 Gibberellin (GA) 20-oxidase
| (a) Sobic.003G379500 | (b) Sobic.001G005300 |
|:---:|:---:|
| ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/IGV/Sobic.003G379500.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/IGV/Sobic.001G005300.png) |

**Caption**: Expressions of (a) Sobic.003G379500 and (b) Sobic.001G005300, genes similar to Gibberellin 20-oxidase. Comparable expression across plant samples (dark red and light red). Plasma-treated seed samples (dark blue) exhibit decreased expression relative to their control counterparts (light blue).

**Interpretation and Implications**: Gibberellins (GAs) are a large family of diterpenoid plant hormones that regulate various developmental processes, including seed germination, leaf expansion, and flower induction. The enzyme GA 20-oxidase plays a central role in the biosynthesis of GAs, converting precursor molecules to bioactive gibberellins. The reduced expression of GA 20-oxidase genes in the plasma-treated seeds suggests a potential decline in the production of gibberellins in these seeds. Considering the pivotal role that gibberellins play in seed germination and early seedling growth, this could imply that plasma treatment might delay or modify these processes (Qin et al. 2013; Oikawa et al. 2004).

## 3.3 Alpha-amylase
| (a) Sobic.004G309000 | (b) Sobic.002G225600 | (c) Sobic.002G225650 |
|:--:|:--:|:--:|
| ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/IGV/Sobic.004G309000.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/IGV/Sobic.002G225600.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/IGV/Sobic.002G225650.png) |

**Caption**: Expressions of (a) Sobic.004G309000 (similar to Alpha-amylase precursor), (b) Sobic.002G225600 (similar to alpha-amylase but subfamily not found) and (c) Sobic.002G225650 (similar to Alpha-amylase). Negligible expression in plant samples (dark red and light red) and plasma-treated seed samples (dark blue), with only control seed samples (light blue) showing discernible expression.

**Interpretation and Implications**: Alpha-amylase is a key enzyme in the mobilization of stored energy during seed germination. The conversion of stored starches into simpler sugars by alpha-amylase provides the necessary energy and carbon skeleton to support the initial stages of seedling growth. This process is crucial as the emerging seedling doesn’t yet have the photosynthetic machinery fully operational to harness energy from light. The conspicuous absence of alpha-amylase gene expression in plasma-treated seeds suggests a potential retardation or modification of the starch degradation pathway. This could lead to delayed energy mobilization during the germination phase. Given the pivotal role alpha-amylase plays in germination, plasma treatment might influence germination rates and initial seedling vigour (Souza et al. 2010).