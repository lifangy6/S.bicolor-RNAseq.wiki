# 1. Quality Control - fastp

* fastp GitHub page: https://github.com/OpenGene/fastp
```
# Download the latest build on SciNet
wget http://opengene.org/fastp/fastp
chmod a+x ./fastp
```
Created prev_analysis directory for the previous analysis:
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