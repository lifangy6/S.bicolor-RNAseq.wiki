# Result

```
        ==========     _____ _    _ ____  _____  ______          _____  
        =====         / ____| |  | |  _ \|  __ \|  ____|   /\   |  __ \ 
          =====      | (___ | |  | | |_) | |__) | |__     /  \  | |  | |
            ====      \___ \| |  | |  _ <|  _  /|  __|   / /\ \ | |  | |
              ====    ____) | |__| | |_) | | \ \| |____ / ____ \| |__| |
        ==========   |_____/ \____/|____/|_|  \_\______/_/    \_\_____/
       Rsubread 2.16.1

//========================== featureCounts setting ===========================\\
||                                                                            ||
||             Input files : 15 BAM files                                     ||
||                                                                            ||
||                           seed_dry_1.bam                                   ||
||                           seed_dry_2.bam                                   ||
||                           seed_dry_3.bam                                   ||
||                           seed_plasma_1.bam                                ||
||                           seed_plasma_2.bam                                ||
||                           seed_plasma_3.bam                                ||
||                           seed_wt_1.bam                                    ||
||                           seed_wt_2.bam                                    ||
||                           seed_wt_3.bam                                    ||
||                           shoot_plasma_1.bam                               ||
||                           shoot_plasma_2.bam                               ||
||                           shoot_plasma_3.bam                               ||
||                           shoot_wt_1.bam                                   ||
||                           shoot_wt_2.bam                                   ||
||                           shoot_wt_3.bam                                   ||
||                                                                            ||
||              Paired-end : yes                                              ||
||        Count read pairs : yes                                              ||
||              Annotation : Sbicolor_v3.1.1_gene_exons.gtf (GTF)             ||
||      Dir for temp files : .                                                ||
||                 Threads : 1                                                ||
||                   Level : meta-feature level                               ||
||      Multimapping reads : counted                                          ||
|| Multi-overlapping reads : not counted                                      ||
||   Min overlapping bases : 1                                                ||
||                                                                            ||
\\============================================================================//

//================================= Running ==================================\\
||                                                                            ||
|| Load annotation file Sbicolor_v3.1.1_gene_exons.gtf ...                    ||
||    Features : 266301                                                       ||
||    Meta-features : 34129                                                   ||
||    Chromosomes/contigs : 90                                                ||
||                                                                            ||
|| Process BAM file seed_dry_1.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 34418556                                             ||
||    Successfully assigned alignments : 16613235 (48.3%)                     ||
||    Running time : 2.21 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_dry_2.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 18472229                                             ||
||    Successfully assigned alignments : 8721793 (47.2%)                      ||
||    Running time : 0.98 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_dry_3.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 30815172                                             ||
||    Successfully assigned alignments : 14419986 (46.8%)                     ||
||    Running time : 1.72 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_plasma_1.bam...                                      ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 41686489                                             ||
||    Successfully assigned alignments : 18345040 (44.0%)                     ||
||    Running time : 4.49 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_plasma_2.bam...                                      ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 27390808                                             ||
||    Successfully assigned alignments : 17988677 (65.7%)                     ||
||    Running time : 2.01 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_plasma_3.bam...                                      ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 34280543                                             ||
||    Successfully assigned alignments : 20552672 (60.0%)                     ||
||    Running time : 2.38 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_wt_1.bam...                                          ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 46817691                                             ||
||    Successfully assigned alignments : 16618126 (35.5%)                     ||
||    Running time : 6.72 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_wt_2.bam...                                          ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 36098891                                             ||
||    Successfully assigned alignments : 20354028 (56.4%)                     ||
||    Running time : 3.45 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_wt_3.bam...                                          ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 43649190                                             ||
||    Successfully assigned alignments : 16918719 (38.8%)                     ||
||    Running time : 5.50 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_plasma_1.bam...                                     ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 25944005                                             ||
||    Successfully assigned alignments : 22922969 (88.4%)                     ||
||    Running time : 1.19 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_plasma_2.bam...                                     ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 26340094                                             ||
||    Successfully assigned alignments : 22875042 (86.8%)                     ||
||    Running time : 1.18 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_plasma_3.bam...                                     ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 25730221                                             ||
||    Successfully assigned alignments : 23141753 (89.9%)                     ||
||    Running time : 1.16 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_wt_1.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 25853692                                             ||
||    Successfully assigned alignments : 23077029 (89.3%)                     ||
||    Running time : 1.09 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_wt_2.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 26515887                                             ||
||    Successfully assigned alignments : 22700716 (85.6%)                     ||
||    Running time : 1.17 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_wt_3.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 25233217                                             ||
||    Successfully assigned alignments : 23299632 (92.3%)                     ||
||    Running time : 1.08 minutes                                             ||
||                                                                            ||
|| Write the final count table.                                               ||
|| Write the read assignment summary.                                         ||
||                                                                            ||
\\============================================================================//

```

```
        ==========     _____ _    _ ____  _____  ______          _____  
        =====         / ____| |  | |  _ \|  __ \|  ____|   /\   |  __ \ 
          =====      | (___ | |  | | |_) | |__) | |__     /  \  | |  | |
            ====      \___ \| |  | |  _ <|  _  /|  __|   / /\ \ | |  | |
              ====    ____) | |__| | |_) | | \ \| |____ / ____ \| |__| |
        ==========   |_____/ \____/|____/|_|  \_\______/_/    \_\_____/
       Rsubread 2.16.1

//========================== featureCounts setting ===========================\\
||                                                                            ||
||             Input files : 15 BAM files                                     ||
||                                                                            ||
||                           seed_dry_1.bam                                   ||
||                           seed_dry_2.bam                                   ||
||                           seed_dry_3.bam                                   ||
||                           seed_plasma_1.bam                                ||
||                           seed_plasma_2.bam                                ||
||                           seed_plasma_3.bam                                ||
||                           seed_wt_1.bam                                    ||
||                           seed_wt_2.bam                                    ||
||                           seed_wt_3.bam                                    ||
||                           shoot_plasma_1.bam                               ||
||                           shoot_plasma_2.bam                               ||
||                           shoot_plasma_3.bam                               ||
||                           shoot_wt_1.bam                                   ||
||                           shoot_wt_2.bam                                   ||
||                           shoot_wt_3.bam                                   ||
||                                                                            ||
||              Paired-end : yes                                              ||
||        Count read pairs : yes                                              ||
||              Annotation : Sbicolor_annotations.gtf (GTF)                   ||
||      Dir for temp files : .                                                ||
||                 Threads : 1                                                ||
||                   Level : meta-feature level                               ||
||      Multimapping reads : counted                                          ||
|| Multi-overlapping reads : not counted                                      ||
||   Min overlapping bases : 1                                                ||
||                                                                            ||
\\============================================================================//

//================================= Running ==================================\\
||                                                                            ||
|| Load annotation file Sbicolor_annotations.gtf ...                          ||
||    Features : 266301                                                       ||
||    Meta-features : 34129                                                   ||
||    Chromosomes/contigs : 90                                                ||
||                                                                            ||
|| Process BAM file seed_dry_1.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 38860843                                             ||
||    Successfully assigned alignments : 17656169 (45.4%)                     ||
||    Running time : 6.58 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_dry_2.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 18472229                                             ||
||    Successfully assigned alignments : 8711782 (47.2%)                      ||
||    Running time : 1.33 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_dry_3.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 30815172                                             ||
||    Successfully assigned alignments : 14407066 (46.8%)                     ||
||    Running time : 1.77 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_plasma_1.bam...                                      ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 68416515                                             ||
||    Successfully assigned alignments : 32597842 (47.6%)                     ||
||    Running time : 11.26 minutes                                            ||
||                                                                            ||
|| Process BAM file seed_plasma_2.bam...                                      ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 27390808                                             ||
||    Successfully assigned alignments : 17979008 (65.6%)                     ||
||    Running time : 1.96 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_plasma_3.bam...                                      ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 34280543                                             ||
||    Successfully assigned alignments : 20546700 (59.9%)                     ||
||    Running time : 1.73 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_wt_1.bam...                                          ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 90419184                                             ||
||    Successfully assigned alignments : 35677078 (39.5%)                     ||
||    Running time : 15.16 minutes                                            ||
||                                                                            ||
|| Process BAM file seed_wt_2.bam...                                          ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 36098891                                             ||
||    Successfully assigned alignments : 20344613 (56.4%)                     ||
||    Running time : 2.51 minutes                                             ||
||                                                                            ||
|| Process BAM file seed_wt_3.bam...                                          ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 43649190                                             ||
||    Successfully assigned alignments : 16909503 (38.7%)                     ||
||    Running time : 2.17 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_plasma_1.bam...                                     ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 53091916                                             ||
||    Successfully assigned alignments : 44993083 (84.7%)                     ||
||    Running time : 8.90 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_plasma_2.bam...                                     ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 26340094                                             ||
||    Successfully assigned alignments : 22870464 (86.8%)                     ||
||    Running time : 1.65 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_plasma_3.bam...                                     ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 25730221                                             ||
||    Successfully assigned alignments : 23137824 (89.9%)                     ||
||    Running time : 1.57 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_wt_1.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 53271340                                             ||
||    Successfully assigned alignments : 44888980 (84.3%)                     ||
||    Running time : 9.22 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_wt_2.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 26515887                                             ||
||    Successfully assigned alignments : 22696327 (85.6%)                     ||
||    Running time : 1.97 minutes                                             ||
||                                                                            ||
|| Process BAM file shoot_wt_3.bam...                                         ||
||    Paired-end reads are included.                                          ||
||    Total alignments : 25233217                                             ||
||    Successfully assigned alignments : 23295294 (92.3%)                     ||
||    Running time : 1.60 minutes                                             ||
||                                                                            ||
|| Write the final count table.                                               ||
|| Write the read assignment summary.                                         ||
||                                                                            ||
\\============================================================================//
```