# Introduction
HISAT2 is a fast and sensitive alignment program for mapping next-generation sequencing reads (both DNA and RNA) to a population of human genomes as well as to a single reference genome.

* [HISAT2 GitHub Page](https://daehwankimlab.github.io/hisat2/)
* [HISAT2 Manual](https://daehwankimlab.github.io/hisat2/manual/)

# Steps
Check [hisat.sh](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/bash/hisat2.sh) for the overall bash script used in SciNet HPC.

## Convert GTF
Convert GTF to HISAT2's known-splice-site format:
```
hisat2_extract_splice_sites.py annotation.gtf > splice_sites.txt
hisat2_extract_exons.py annotation.gtf > exons.txt
```

## Build Index
Build the HISAT2 index:
```
hisat2-build -p 8 --ss splice_sites.txt --exon exons.txt reference.fa species_index
```

## Run HISAT2
```
hisat2 -p 8 --phred33 -x species_index -1 read_1.fq -2 read_1.fq -S sample.sam
```
* `-p` - # of threads
* `--phred33` - Input qualities are ASCII chars equal to the [Phred quality](http://en.wikipedia.org/wiki/Phred_quality_score) plus 33. This is also called the “Phred+33” encoding, which is used by the very latest Illumina pipelines.
* `-x` - Index
* `-1` & `-2` - Read 1 & read 2 for paired-end reads
* `-S` - Output sam files

## SAM to BAM
