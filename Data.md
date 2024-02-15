# Dry Seeds Data Overview
* Study: Gene expression analysis of Sorghum bicolor BTx623
* [Seed reads from developmental atlas](https://www.ncbi.nlm.nih.gov/sra?term=(seed)%20AND%20SRA558539)

| Accession   | Sample             | Run        | # of Spots | # of Bases | Size  | GC Content | Published  |
|------------|--------------------|------------|------------|------------|-------|------------|------------|
| [SRX2775026](https://www.ncbi.nlm.nih.gov/sra/SRX2775026[accn]) | seed dry - 033-H01 | [SRR5493920](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR5493920) | 26.7M | 8.1G       | 3.3Gb | 49% | 2017-05-02 |
| [SRX2775034](https://www.ncbi.nlm.nih.gov/sra/SRX2775034[accn]) | seed dry - 033-H02 | [SRR5493928](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR5493928) | 15.1M | 4.6G       | 1.8Gb | 47.7% | 2017-05-02 |
| [SRX2775039](https://www.ncbi.nlm.nih.gov/sra/SRX2775039[accn]) | seed dry - 033-H03 | [SRR5493933](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR5493933) | 24.2M | 7.3G       | 2.9Gb | 49.3% | 2017-05-02 |


## SRA Toolkit Downloading
Use `prefetch` to download a run, in this case over *https*:
```
$ prefetch SRR000001

2016-12-01T15:51:52 prefetch.2.8.0: 1) Downloading 'SRR000001'...
2016-12-01T15:51:52 prefetch.2.8.0:  Downloading via http...
2016-12-01T15:52:22 prefetch.2.8.0: 1) 'SRR000001' was downloaded successfully
```

Use `fastq-dump` to convert file to fastq:
```
$ fastq-dump SRR000001
Read 470985 spots for SRR000001
Written 470985 spots for SRR000001
```

Use `fastq-dump` to convert and split paired-end fastq files:
```
$ fastq-dump --split-files SRR000001
```