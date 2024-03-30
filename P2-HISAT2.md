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

This part is generated with the old HISAT2 run with 4 conditions.