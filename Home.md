## Welcome to the McCann_etal_Snail_microbiome wiki!

This repository contains all the scripts used in the microbiome analysis of in McCann et al. (submitted).

Some of the analysis include:

- Qiime2

- Decontamination: which involved 3 steps:
1. Scripts to convert the files from Qiime2 output into a "phyloseq" format for R 
2. Script to identify the contaminants in R (called Decontam).
3. Scripts to retrieve the table back removing the taxa found to be possible contaminants (after the R Decontam analysis).

- Commands that were used to analyse microbiome biodiversity data in Microbiome Analyst.
