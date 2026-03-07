### Office Hour Questions: 26th February, 2026

_1. For Assignment 1, I was not sure whether I had to manually re-download all the packages my analysis required, or could I just load them using the library function?_

**Answer:** The bcb420 base image already has some packages installed which you can view via docker If you are using an additional libraries not in this base image, then you should download it.

These are the packages already on the base image:

knitr, rmarkdown, httr, RColorBrewer, ggplot2, ggpubr, kableExtra, limma, edgeR, ComplexHeatmap, devtools, , GEOquery ,GEOmetadb, BiocGenerics, biomaRt, GSEABase, GSVA, BiocStyle, BiocParallel, seurat, xaringan, bookdown, gprofiler2, GSA, RCy3, fgsea, DESeq2, SummarizedExperiment, recount, GenomicDataCommons, RTCGAToolbox, pheatmap

_2. When I was testing the docker compilation command, I got errors that it could not reach biomart/ time out issues. Is that a potential problem for Ass2?_

**Answer:** Assignment 1's docker command takes into account biomaRt and its problems. Assignment 2 does not have any packages like that.

_3. Is WikiPathways a good package for pathway analysis?_

**Answer:** For assignment 2, we need a comprehensive library like the GMT file we talked about in class. That has mutliple pathways which can be useful for analysis.


**Other Notes:**

1. Use Assignment 1 subsections in your Assignment 2 to give introduce your dataset.
2. Use the lab notebooks to understand the analysis portion.


### After Class Questions: 3rd March, 2026

Notes:

1. Use GMT file for both thresholded and non-thresholded analysis.

