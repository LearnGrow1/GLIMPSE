# GLIMPSE: Decoding Gene Expression from Whole-Slide Images for Low-Cost Breast Cancer Molecular Profiling
This repository contains the code from our paper to predict PAM50 gene expression from breast cancer whole-slide images (WSIs) in the TCGA-BRCA cohort. The aim is a fully reproducible pipeline, starting from the public slide files and ending with the cross-validation as reported in the paper

# Overview of the pipeline
The pipeline has four main steps:
Download the TCGA-BRCA whole-slide images and the gene-expression data.  Implemented in: GLIMPSE_Preprocessing.ipynb
Preprocessing: tile extraction, tile quality filtering and stain normalization. Implemented in: GLIMPSE_Preprocessing.ipynb
Feature extraction: one MedSigLIP embedding (1152 dimensions) per tile. Implemented in: GLIMPSE_MedSigTransGate
Training and evaluation: stratified patient-level 10-fold cross-validation. Implemented in: GLIMPSE_MedSigTransGate
