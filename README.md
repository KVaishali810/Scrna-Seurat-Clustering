# Single Cell RNA-seq Clustering with Seurat

An R notebook that performs scRNA-seq analysis including
QC, normalization, PCA, UMAP clustering and marker detection.

## What it does
- Simulates scRNA-seq count matrix (200 cells, 50 genes)
- Creates Seurat object and performs QC
- Normalizes and scales data
- Finds variable features
- Runs PCA dimensionality reduction
- Clusters cells with FindNeighbors + FindClusters
- Runs UMAP visualization
- Finds marker genes per cluster
- Annotates cell types

## Cell types identified
- T cells (70 cells) : CCR7, CD3G, CD8B
- B cells (70 cells) : CD79A, CD79B, PAX5
- Monocytes (60 cells) : CD14, CTSS, SERPINA1

## Packages used
- Seurat — single cell analysis
- ggplot2 — visualization
- dplyr — data manipulation

## Key concepts learned
- scRNA-seq data structure
- Normalization and scaling
- PCA dimensionality reduction
- UMAP visualization
- Graph based clustering
- Marker gene detection
- Cell type annotation

## Author
K Vaishali
MSc Bioinformatics
