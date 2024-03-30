# 1. Quality Control - fastp

* fastp GitHub page: https://github.com/OpenGene/fastp
```
# Download the latest build on SciNet
wget http://opengene.org/fastp/fastp
chmod a+x ./fastp
```
Created `prev_analysis` directory for the analysis:
* `fastp`: main function
* `fastq_files`: directory for storing original raw fastq files
  * `seed/shoot_plasma/wt_*_*.fq`
  * …
* `html`: directory for storing HTML reports
  * `seed/shoot_plasma/wt_*.html`
  * …
* `jsons`: directory for storing json files
  * `seed/shoot_plasma/wt_*.json`
  * …
* `processed`: directory for storing filtered fastq files (same naming pattern)
  * `seed/shoot_plasma/wt_*_*.fq`
  * …

```
# Sample command for fastp function
./fastp -i fastq_files/[seed/shoot_plasma/wt_*_*].fq -I fastq_files/[seed/shoot_plasma/wt_*_*].fq -o processed/[seed/shoot_plasma/wt_*_*].fq -O processed/[seed/shoot_plasma/wt_*_*].fq -h html/[seed/shoot_plasma/wt_*].html -j jsons/[seed/shoot_plasma/wt_*].json

# -i -I pair-end inputs
# -o -O processed outputs
# -h html output
# -j json output
```
* Runtime: ~100 seconds for each sample
* Default settings for filtering out bad reads (for specific details, check [fastp#features](https://github.com/OpenGene/fastp#features))

# 2. rRNA Filering - RiboDetector

* RiboDetector: https://github.com/hzi-bifo/RiboDetector

```
# Installation under conda environment
module load anaconda3
conda create -n ribodetector python=3.8
source activate ribodetector
pip install ribodetector

ribodetector_cpu -t 20 \
-l 100 \
-i fastp_processed/seed_plasma_1_1.fq fastp_processed/seed_plasma_1_2.fq \
-e norrna \
-o seed_plasma_norna_1_1.fq seed_plasma_norna_1_2.fq
```

# 3. Read Selecting - BWA
> The tool bwa-mem2 is the next version of the bwa-mem algorithm in [bwa](https://github.com/lh3/bwa). It produces alignment identical to bwa and is ~1.3-3.1x faster depending on the use-case, dataset and the running machine.

* bwa (Burrows-Wheeler Aligner) page: https://bio-bwa.sourceforge.net/
* bwa-mem2 (next version) GitHub page: https://github.com/bwa-mem2/bwa-mem2

```
# Loading modules on SciNet
module load NiaEnv/2019b
module load bwa-mem2
```

```
# Indexing the reference sequence
bwa-mem2 index -p Sbicolor_prefix Sbicolor_reference.fa

[bwa_index] Pack FASTA... 3.68 sec
* Entering FMI_search
init ticks = 48131571040
ref seq len = 1417727410
binary seq ticks = 28440516566
build index ticks = 450925288026
ref_seq_len = 1417727410
count = 0, 395755878, 708863705, 1021971532, 1417727410
BWT[782571665] = 4
CP_SHIFT = 5, CP_MASK = 31
sizeof CP_OCC = 64
max_occ_ind = 44303981
ref_seq_len = 1417727410
count = 0, 395755878, 708863705, 1021971532, 1417727410
BWT[782571665] = 4
CP_SHIFT = 6, CP_MASK = 63
sizeof CP_OCC = 64
max_occ_ind = 22151990
Total time taken: 316.5414
```

```
# Mapping for pair-end sequences
bwa-mem2 mem -t 8 Sbicolor_prefix read1.fq read2.fq > out.sam
```

* Mappings are done by bash scripts and job submitting
* Each mapping takes ~15 minutes (mind the job time limit)

# 4. Read Mapping - TopHat

* Download TopHat: [https://ccb.jhu.edu/software/tophat/manual.shtml](https://ccb.jhu.edu/software/tophat/tutorial.shtml)

```
# Prerequisite
module load bowtie2
module load samtools

# Choose the linux version for SciNet
tar zxvf tophat-2.1.1.Linux_x86_64.tar

# Create symbolic link for tophat function so you can just call "tophat" on current directory
ln -s ~/tophat-2.0.0.Linux_x86_64/tophat 
```

* Bash script:
```
#!/bin/bash

#SBATCH --job-name tophat_job
#SBATCH --nodes=8
#SBATCH --ntasks-per-node=40
#SBATCH --time=12:00:00
#SBATCH --output=/scratch/n/nprovart/lifangy6/outputs/tophat_output_%j.out

# Loading modules needed
module load NiaEnv/2019b
module load bowtie2/2.4.4
module load samtools/1.13

cd $SLURM_SUBMIT_DIR

./tophat -p 320 -o tophat_output/seed_plasma_1 --library-type=fr-firststrand Sbicolor_index fastp_processed/seed_plasma_1_1.fq fastp_processed/seed_plasma_1_2.fq
./tophat -p 320 -o tophat_output/seed_plasma_2 --library-type=fr-firststrand Sbicolor_index fastp_processed/seed_plasma_2_1.fq fastp_processed/seed_plasma_2_2.fq
./tophat -p 320 -o tophat_output/seed_plasma_3 --library-type=fr-firststrand Sbicolor_index fastp_processed/seed_plasma_3_1.fq fastp_processed/seed_plasma_3_2.fq

./tophat -p 320 -o tophat_output/seed_wt_1 --library-type=fr-firststrand Sbicolor_index fastp_processed/seed_wt_1_1.fq fastp_processed/seed_wt_1_2.fq
./tophat -p 320 -o tophat_output/seed_wt_2 --library-type=fr-firststrand Sbicolor_index fastp_processed/seed_wt_2_1.fq fastp_processed/seed_wt_2_2.fq
./tophat -p 320 -o tophat_output/seed_wt_3 --library-type=fr-firststrand Sbicolor_index fastp_processed/seed_wt_3_1.fq fastp_processed/seed_wt_3_2.fq


./tophat -p 320 -o tophat_output/shoot_plasma_1 --library-type=fr-firststrand Sbicolor_index fastp_processed/shoot_plasma_1_1.fq fastp_processed/shoot_plasma_1_2.fq
./tophat -p 320 -o tophat_output/shoot_plasma_2 --library-type=fr-firststrand Sbicolor_index fastp_processed/shoot_plasma_2_1.fq fastp_processed/shoot_plasma_2_2.fq
./tophat -p 320 -o tophat_output/shoot_plasma_3 --library-type=fr-firststrand Sbicolor_index fastp_processed/shoot_plasma_3_1.fq fastp_processed/shoot_plasma_3_2.fq

./tophat -p 320 -o tophat_output/shoot_wt_1 --library-type=fr-firststrand Sbicolor_index fastp_processed/shoot_wt_1_1.fq fastp_processed/shoot_wt_1_2.fq
./tophat -p 320 -o tophat_output/shoot_wt_2 --library-type=fr-firststrand Sbicolor_index fastp_processed/shoot_wt_2_1.fq fastp_processed/shoot_wt_2_2.fq
./tophat -p 320 -o tophat_output/shoot_wt_3 --library-type=fr-firststrand Sbicolor_index fastp_processed/shoot_wt_3_1.fq fastp_processed/shoot_wt_3_2.fq

echo "TopHat complete."
```
* Extreme long runtime…not sure if 1 mapping can be done in 12 hours…1 mapping is definitely > 6 hrs


# 5. Compare Annotation Files
There are two available annotation files in Phytozome:
* `Sbicolor_454_v3.1.1.gene.gff3.gz`: GFF3 format representation of all mRNA sequences (UTR, CDS). Genomic coordinates are relative to the reference sequence in column 1
* `Sbicolor_454_v3.1.1.gene_exons.gff3.gz`: GFF3 format representation of all mRNA sequences as above, but with exon subfeatures. Genomic coordinates are relative to the reference sequence in column 1

```
gunzip Sbicolor_454_v3.1.1.gene.gff3.gz Sbicolor_v3.1.1_gene.gtf
gunzip Sbicolor_454_v3.1.1.gene_exons.gff3.gz Sbicolor_v3.1.1_gene_exons.gtf

module load NiaEnv/2018a
module load gcc/7.3.0
module load hisat2/2.1.0

hisat2_extract_splice_sites.py Sbicolor_v3.1.1_gene.gtf > ss_gene.txt
hisat2_extract_exons.py Sbicolor_v3.1.1_gene.gtf > exons_gene.txt

hisat2_extract_splice_sites.py Sbicolor_v3.1.1_gene_exons.gtf > ss_gene_exons.txt
hisat2_extract_exons.py Sbicolor_v3.1.1_gene_exons.gtf > exons_gene_exons.txt
```
Compare headlines of both GTF files:
```
$ head Sbicolor_v3.1.1_gene.gtf
Chr01   phytozomev12    CDS     1951    2454    .       +       0       transcript_id "Sobic.001G000100.1.v3.2"; gene_id "Sobic.001G000100.v3.2"; gene_name "Sobic.001G000100";
Chr01   phytozomev12    CDS     2473    2616    .       +       0       transcript_id "Sobic.001G000100.1.v3.2"; gene_id "Sobic.001G000100.v3.2"; gene_name "Sobic.001G000100";
Chr01   phytozomev12    exon    11180   11531   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    11649   11732   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    11892   12152   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    12689   12786   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    12895   13000   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    13094   13182   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    13278   13400   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    13637   13908   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";

$ head Sbicolor_v3.1.1_gene_exons.gtf
Chr01   phytozomev12    exon    1951    2454    .       +       .       transcript_id "Sobic.001G000100.1.v3.2"; gene_id "Sobic.001G000100.v3.2"; gene_name "Sobic.001G000100";
Chr01   phytozomev12    exon    2473    2616    .       +       .       transcript_id "Sobic.001G000100.1.v3.2"; gene_id "Sobic.001G000100.v3.2"; gene_name "Sobic.001G000100";
Chr01   phytozomev12    CDS     1951    2454    .       +       0       transcript_id "Sobic.001G000100.1.v3.2"; gene_id "Sobic.001G000100.v3.2"; gene_name "Sobic.001G000100";
Chr01   phytozomev12    CDS     2473    2616    .       +       0       transcript_id "Sobic.001G000100.1.v3.2"; gene_id "Sobic.001G000100.v3.2"; gene_name "Sobic.001G000100";
Chr01   phytozomev12    exon    11180   11531   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    11649   11732   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    11892   12152   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    12689   12786   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    12895   13000   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
Chr01   phytozomev12    exon    13094   13182   .       -       .       transcript_id "Sobic.001G000200.1.v3.2"; gene_id "Sobic.001G000200.v3.2"; gene_name "Sobic.001G000200";
```
`Sbicolor_v3.1.1_gene_exons.gtf` has extra lines that record CDS as exon as well.

Try featureCounts with different GTF files to see if there's any difference in read counting (alignment rate):

|                    | Sbicolor_v3.1.1_gene.gtf | Sbicolor_v3.1.1_gene_exons.gtf |
|--------------------|:------------------------:|:------------------------------:|
| shoot_plasma_1.bam |           85.5%          |              88.4%             |
| shoot_plasma_2.bam |           84.1%          |              86.8%             |
| shoot_plasma_3.bam |           87.2%          |              89.9%             |
| shoot_wt_1.bam     |           86.5%          |              89.3%             |
| shoot_wt_2.bam     |           82.9%          |              85.6%             |
| shoot_wt_3.bam     |           89.4%          |              92.3%             |
| seed_plasma_1.bam  |           42.5%          |              44.0%             |
| seed_plasma_2.bam  |           63.4%          |              65.7%             |
| seed_plasma_3.bam  |           57.9%          |              60.0%             |
| seed_wt_1.bam      |           34.3%          |              35.5%             |
| seed_wt_2.bam      |           54.5%          |              56.4%             |
| seed_wt_3.bam      |           37.4%          |              38.8%             |

Alignment rates all increased a bit with `Sbicolor_gene_exons.gtf`, which seems to be due to the extra/duplicated exon lines in `Sbicolor_gene_exons.gtf`.

# 6. Compare Read Counter - featureCounts & HTSeq
HTSeq results were loaded into R and processed with DESeq2 pipeline just like featureCounts, here's some comparisons:

## 6.1 PCA
|         | 2D | 3D |
|:-------------:|:--:|:--:|
| featureCounts | ![pca_featureCounts](https://github.com/lifangy6/S.bicolorRNAseq/assets/90292683/9670c697-aa40-4fac-a5ca-263e94ba0831) | ![pca_pc3_featureCounts](https://github.com/lifangy6/S.bicolorRNAseq/assets/90292683/797ae983-76a7-485a-834b-89a6c1422cb8) |
|     HTSeq     | ![pca_HTSeq](https://github.com/lifangy6/S.bicolorRNAseq/assets/90292683/c91469fb-4734-45a9-a87e-d93db00e0e15) | ![pca_pc3_HTSeq](https://github.com/lifangy6/S.bicolorRNAseq/assets/90292683/d2c45455-d635-41b8-af63-0b8f2f60c403) |

* Shoot (or was called plant) samples cluster together whether there's plasma
* Seed samples with/without plasma form two separate clusters

Conclusion: identical.

## 6.2 Hierarchical Clustering
| featureCounts | HTSeq |
|:--:|:--:|
![deseq2_hc](https://github.com/lifangy6/S.bicolorRNAseq/assets/90292683/604596fb-dc09-43fc-b5db-7bc23a5c7591) | ![HTSeq_hc_euclidean](https://github.com/lifangy6/S.bicolorRNAseq/assets/90292683/392b83e4-a256-459f-85fb-aa512d94d038) |

Conclusion: identical.


# 7. Overlap Analysis

## 7.1 DeepVenn

|             | Overlap of DESeq2 and Cufflinks DEGs | Overlap of My and Tak's Cufflinks DEGs |
|:-----------:|:------------------------------------:|:--------------------------------------:|
|     All     | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20DESeq2%20and%20Cufflinks%20DEGs%20with%20all.png) | ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20My%20and%20Tak's%20Cufflinks%20DEGs%20with%20all.png)                                |
|  Name-only  |![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20DESeq2%20and%20Cufflinks%20DEGs%20with%20name.png)|  ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20My%20and%20Tak's%20Cufflinks%20DEGs%20with%20name.png)                                      |
| Number-only |![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20DESeq2%20and%20Cufflinks%20DEGs%20with%20number.png)| ![](https://github.com/lifangy6/S.bicolorRNAseq/blob/main/figure/DeepVenn/Overlap%20of%20My%20and%20Tak's%20Cufflinks%20DEGs%20with%20number.png)                                       |


## 7.2 UpsetR

Debugging website (just for record):
* https://stackoverflow.com/questions/23666611/error-in-data-frame-undefined-columns-selected
* https://stackoverflow.com/questions/75871892/error-in-start-colend-col-argument-of-length-0-upsetr
* https://stackoverflow.com/questions/62295398/trying-to-plot-upsetr-and-getting-an-error



