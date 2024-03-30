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

## 2.4 SAM to BAM
Convert SAM files to BAM files and sort them:
```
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

