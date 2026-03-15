
# Overview

### 1. I recall in the lecture that the Professor mentioned that she primarily uses edgeR for her analysis. Online, on Bioconductor Forums and Reddit, most people use edgeR and DESEQ2.  I think more than considering which library is easier, it is important to understand the use of each library, and the model each library is based on for differential analysis.

### 2.1 - 2.2. We start by reading in the data using the GEOquery library, and once we read in this data, it is a good practice to look at the column names, to understand the structure of the files.


```
GSE_ID <- "GSE233947"
# Download supplementary files into ./data/GSE233947/
# (If already downloaded, GEOquery will reuse existing files.)
dir.create("data", showWarnings = FALSE)
supp <- GEOquery::getGEOSuppFiles(
GSE_ID,
makeDirectory = TRUE,
baseDir = "data"
)


```

```
counts_file <- file.path("data", GSE_ID, "GSE233947_FeatureCounts_V31genes_RawCounts_ENSG.t
stopifnot(file.exists(counts_file))
fc <- readr::read_tsv(counts_file, show_col_types = FALSE)
# Peek at the columns
names(fc)[1:min(12, ncol(fc))]

```
The dataset has a Gene column, and 9 other sample counts.

### 2.2.1. Let us generate a unified count matrix for all samples i.e. create a gene x count matrix. For Assignment 1, instead of using dplyr, I wrote a for loop, and looped over each file, extracting the associated column. Using dplyr condenses your code and makes it much cleaner, and is something I should learn how to use.


```
sample_cols <- colnames(fc)
counts <- fc %>%
dplyr::select( all_of(sample_cols)) %>%
as.data.frame()
rownames(counts) <- counts$Gene
counts$Gene <- NULL
counts <- as.matrix(counts)
storage.mode(counts) <- "integer"


```

### 2.3 The file names for all 9 samples, contains the treatment conditions. We can generate a metadata table, so that we can link each sample to its respective treatment conditions.

```
#design matrix - 
samples <- colnames(counts)[1:ncol(counts)]
cellline  <- unlist(lapply(samples,FUN =
                             function(x){unlist(strsplit(x,split = "_"))[2]}))       
treatment <- unlist(lapply(samples,FUN = 
                             function(x){unlist(strsplit(x,split = "_"))[3]}))     
meta <- data.frame(samples, cellline, treatment)

```

### 2.4 Let us now perform Identifier Mapping. Our counts data matrix only contains ENSEMBL IDs as rownames but does not have HGNC gene symbols. Let us use package biomaRt and map each ENSEMBL ID to its HGNC symbol.


```
strip_ensembl_version <- function(x) sub("\\..*$", "", x)
kable_head <- function(x, n = 5, caption = NULL) {
knitr::kable(utils::head(x, n), caption = caption)
}

mapped_counts <- data.frame(ensembl_gene_id = rownames(counts),counts)
ids<- mapped_counts$ensembl_gene_id
if (any(grepl("^ENSG", strip_ensembl_version(ids)))) {
library(biomaRt)
ensembl_ids <- unique(strip_ensembl_version(ids))
ensembl <- useMart("ensembl", dataset = "hsapiens_gene_ensembl")
map <- getBM(
attributes = c("ensembl_gene_id", "hgnc_symbol"),
filters = "ensembl_gene_id",
values = ensembl_ids,
mart = ensembl
)

kable_head(map, 10, paste(": mapping preview"))
counts_mapped <- mapped_counts %>%
left_join(map, by = "ensembl_gene_id") %>%
dplyr::select( ensembl_gene_id,hgnc_symbol, everything())
kable_head(counts_mapped[, 1:min(8, ncol(counts_mapped))], 5, paste(": mapped table previ
}

````
### 3. Low read counts indicate technical variation, and do not contribute to our dataset meaningfully. Let us filter these genes, by quality control.

There are two ways to perform quality control, but you need to know what your design model is. Both methods require you to know what primary question you are investigating, and how you will deal with replicates.

### 3.1. Let us use edgeR's filterByExpr function. Here, we declare our model matrix to be treatment+cell line, and we filter by this design.


```
design <- model.matrix(~ 0 +  treatment+ cellline, data = meta)
keep <- edgeR::filterByExpr(dge, design)
dge_f <- dge[keep, , keep.lib.sizes = FALSE]

dim(dge)
## [1] 62248   9
  
dim(dge_f)
## [1] 14704   9
  

```

### 3.2. We then perform TMM normalization using edgeR library.


```
dge_f <- edgeR::calcNormFactors(dge_f, method = "TMM")

```

### 3.3. - 3.4. Next, let us generate an MDS plot using the plotMDS function. An MDS plot although looks similar to a PCA plot, differs in the assumption in the distances between samples.
MDS plots help us detect outliers, understand clustering conditions, and helps design our model. We can either color it by treatment

```
current_colors <- RColorBrewer::brewer.pal(n = length(unique(meta$treatment)), "Set2")
names(current_colors) <- levels(factor(meta$treatment))
plotMDS(dge_f,
labels = meta$treatment,
col = current_colors[meta$treatment],
main = "MDS plot (colored by treatment)"
)
legend("topright",
legend = names(current_colors),
col = current_colors,
pch = 16,
bty = "n"
)
```

OR colour it by cell line


```
current_colors_cellline <- RColorBrewer::brewer.pal(n = length(unique(meta$cellline)), "Set
names(current_colors_cellline) <- levels(factor(meta$cellline))
plotMDS(dge_f,
labels = meta$cellline,
col = current_colors_cellline[meta$cellline],
main = "MDS plot (colored by cellline)"
)
legend("topright",
legend = names(current_colors_cellline),
col = current_colors_cellline,
pch = 16,
bty = "n"
)

```

**Inference:**

We infer that our samples cluster well, with no clear outliers. However, the NT treatment condition seems to be spaced far away.


### 3.5. Applying logCPM via edgeR, allows us to assess our metrics of mean, median, 1st quartile, 3rd quartile, etc, to assess out data quality.

```
lcpm <- edgeR::cpm(dge_f, log = TRUE, prior.count = 1)
summary(as.vector(lcpm))
##    
Min. 1st Qu.  Median    
Mean 3rd Qu.    
Max. 
##  -3.235   2.148   3.998   3.847   5.480  16.879
```














