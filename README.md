# GLIMPSE: Decoding Gene Expression from Whole-Slide Images for Low-Cost Breast Cancer Molecular Profiling

This repository contains the code from our paper to predict PAM50 gene expression from breast cancer whole-slide images (WSIs) in the TCGA-BRCA cohort. The aim is a fully reproducible pipeline, starting from the public slide files and ending with the cross-validation results reported in the paper.

## Overview of the pipeline

The pipeline has four main steps:

1. **Download** the TCGA-BRCA whole-slide images from the NCI Genomic Data Commons (GDC) and the gene-expression data from UCSC Xena.
   Implemented in: `GLIMPSE_Preprocessing.ipynb`
2. **Preprocessing**: tile extraction, tile quality filtering and stain normalization.
   Implemented in: `GLIMPSE_Preprocessing.ipynb`
3. **Feature extraction**: one MedSigLIP embedding (1152 dimensions) per tile.
   Implemented in: `GLIMPSE_MedSigTransGate_.ipynb`
4. **Training and evaluation**: stratified patient-level 10-fold cross-validation.
   Implemented in: `GLIMPSE_MedSigTransGate_.ipynb`

## Files

| File | Content |
| :--- | :--- |
| `GLIMPSE_Preprocessing.ipynb` | Slide reading, tiling, tile filtering and stain normalization |
| `GLIMPSE_MedSigTransGate_.ipynb` | Embedding extraction, model training and cross-validation |
| `GLIMPSE_VisualizationCode.ipynb` | Code for the figures |
| `pam50_genes_data.csv` | PAM50 gene-expression labels |
| `splits_10fold.json` | Patient IDs of the training and test parts of each of the 10 folds |
