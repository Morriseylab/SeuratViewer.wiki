# SeuratViewer

Welcome to the SeuratViewer wiki!

SeuratViewer is an R-Shiny based website for viewing single cell RNA-Seq data analysed using [Seurat](https://satijalab.org/seurat/) (version 3). The pipeline for this is available [here](https://github.com/Morriseylab/scripts/blob/master/scRNA_seurat_pipeline.R)

The input for this website is the Seurat object saved as an RData/RDS object.SeuratViewer reads in the expression data, sample data, feature annotation, dimensionality reduction/ clustering, and marker gene information and enables users to view and interact with their single-cell RNAseq data. The website also provides additional functionalities such as performing differential expression analysis and trajectory analysis, downloading plots and looking at ligand-receptor interactions.

### Dimensionality Reduction and Clustering

![Screenshot1](https://github.com/bapoorva/scrnabrowser/blob/master/Screen%20Shot%202019-11-08%20at%203.32.57%20PM.png)

### Differential Expression
![Screenshot2](https://github.com/bapoorva/scrnabrowser/blob/master/Screen%20Shot%202019-11-08%20at%203.35.00%20PM.png)

### Heatmap
![Screenshot3](https://github.com/bapoorva/scrnabrowser/blob/master/Screen%20Shot%202019-11-08%20at%203.25.24%20PM.png)

### Ligand-Receptor Interaction network
![ScreenShot4](https://github.com/bapoorva/scrnabrowser/blob/master/Screen%20Shot%202019-11-08%20at%203.27.31%20PM.png)
