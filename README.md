# TCGA-LUAD CAF Signature Analysis

R code for the TCGA-LUAD analyses associated with the manuscript *Klf4-dependent pivotal role of mature smooth muscle-derived lineage progenitor cells in lung cancer progression* (under revision). This repository reproduces the gene-signature scoring, survival analysis, and immune-infiltration comparisons based on a CAF (cancer-associated fibroblast) Klf4 KO vs. WT gene expression signature.

## Overview

The analysis (`TCGA_analysis.Rmd`) does the following:

1. Downloads TCGA-LUAD RNA-seq count data via `TCGAbiolinks` (STAR-Counts workflow).
2. Derives KO-high and WT-high gene signatures from a mouse CAF differential expression dataset and converts mouse gene symbols to human orthologs.
3. Scores each TCGA-LUAD sample for both signatures using single-sample GSEA (`GSVA`/`ssgseaParam`).
4. Stratifies patients into top-30% CAF_KO-high and CAF_WT-high groups and compares overall survival (`TCGAanalyze_survival`).
5. Compares immune subtype distribution and immune cell infiltration (Thorsson et al. immune landscape data) between CAF groups.
6. Separately stratifies patients by KLF4 expression (high vs. low) and compares survival and clinical confounders (age, sex, stage).

## Repository contents

| File | Description |
|---|---|
| `TCGA_analysis.Rmd` | Main R Markdown analysis script (all steps above). |
| `CAF_KOvWT_DGE.csv` | Differential gene expression results (Klf4 KO vs. WT) from the mouse CAF RNA-seq experiment. Used to define the CAF_KO and CAF_WT gene signatures (`padj < 0.05`, `|log2FC| >= 1`). |
| `Immune_Landscape_Thorsson_tb.csv` | Immune subtype and immune cell infiltration data from Thorsson et al. (*Immunity*, 2018), "The Immune Landscape of Cancer." Filtered in the script to TCGA-LUAD samples. |
| `mart_export_mu_hu_homo_clean.csv` | Mouse-to-human gene ortholog mapping table (Ensembl BioMart export), used to convert the CAF signature genes from mouse to human symbols. |

## Data not included in this repository

- **`TCGA_LUAD_count.rda`** — TCGA-LUAD `SummarizedExperiment` object (gene counts/TPM) prepared via `TCGAbiolinks::GDCprepare()`. This file is large and is hosted on Google Drive: **[link](https://drive.google.com/file/d/1jCiV6Upj3qe9XbaE_bbTMpCPcG3wVXDj/view?usp=drive_link)**. Download it and place it in the repository root (or update the `load()` path in the Rmd) before running the script.


If you use this code, please cite the associated manuscript (citation to be added upon publication).
