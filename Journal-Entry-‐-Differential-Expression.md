### Overall Time Taken: 2 hrs

## Steps Completed:

## 1. Setting up the book
_**Time Taken: 30 minutes**_

1. I added the DE repo by the following the code below and then checked if that was successful:

```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2> git remote add external https://github.com/bcb420-2026/Exercise_differential_expression

PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2> git remote -v
external        https://github.com/bcb420-2026/Exercise_differential_expression.git(fetch)
external        https://github.com/bcb420-2026/Exercise_differential_expression.git (push)
origin  https://github.com/bcb420-2026/Tanaya_Datar.git (fetch)
origin  https://github.com/bcb420-2026/Tanaya_Datar.git (push)

```

2. I then added the repository as a subtree by the following code, and then rendered the notebook in RStudio.:

```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO> git subtree add --prefix=in_class_exercises/differential_expression external_exercise4 main --squash
git fetch external main
remote: Enumerating objects: 79, done.
remote: Counting objects: 100% (79/79), done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 79 (delta 23), reused 66 (delta 15), pack-reused 0 (from 0)
Unpacking objects: 100% (79/79), 387.07 KiB | 815.00 KiB/s, done.
From https://github.com/bcb420-2026/Exercise_differential_expression
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> external/main
Added dir 'HW2/in_class_exercises/using_geometadb'
```
# Overview

1. I recall in the lecture that the Professor mentioned that she primarily uses edgeR for her analysis. Online, on Bioconductor Forums and Reddit, most people use edgeR and DESEQ2.  I think more than considering which library is easier, it is important to understand the use of each library, and the model each library is based on for differential analysis.

# Getting the Data

2.1 - 2.2. We start by reading in the data using the GEOquery library, and once we read in this data, it is a good practice to look at the column names, to understand the structure of the files.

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

2.2.1. Let us generate a unified count matrix for all samples i.e. create a gene x count matrix. For Assignment 1, instead of using dplyr, I wrote a for loop, and looped over each file, extracting the associated column. Using dplyr condenses your code and makes it much cleaner, and is something I should learn how to use.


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

2.3 The file names for all 9 samples, contains the treatment conditions. We can generate a metadata table, so that we can link each sample to its respective treatment conditions.

```
#design matrix - 
samples <- colnames(counts)[1:ncol(counts)]
cellline  <- unlist(lapply(samples,FUN =
                             function(x){unlist(strsplit(x,split = "_"))[2]}))       
treatment <- unlist(lapply(samples,FUN = 
                             function(x){unlist(strsplit(x,split = "_"))[3]}))     
meta <- data.frame(samples, cellline, treatment)

```

2.4 Let us now perform Identifier Mapping. Our counts data matrix only contains ENSEMBL IDs as rownames but does not have HGNC gene symbols. Let us use package biomaRt and map each ENSEMBL ID to its HGNC symbol.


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
# QC, filtering and identifier mapping

3. Low read counts indicate technical variation, and do not contribute to our dataset meaningfully. Let us filter these genes, by quality control.

There are two ways to perform quality control, but you need to know what your design model is. Both methods require you to know what primary question you are investigating, and how you will deal with replicates.

3.1. Let us use edgeR's filterByExpr function. Here, we declare our model matrix to be treatment+cell line, and we filter by this design.


```
design <- model.matrix(~ 0 +  treatment+ cellline, data = meta)
keep <- edgeR::filterByExpr(dge, design)
dge_f <- dge[keep, , keep.lib.sizes = FALSE]

dim(dge)
## [1] 62248   9
  
dim(dge_f)
## [1] 14704   9
  

```

3.2. We then perform TMM normalization using edgeR library.


```
dge_f <- edgeR::calcNormFactors(dge_f, method = "TMM")

```

3.3. - 3.4. Next, let us generate an MDS plot using the plotMDS function. An MDS plot although looks similar to a PCA plot, differs in the assumption in the distances between samples.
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


3.5. Applying logCPM via edgeR, allows us to assess our metrics of mean, median, 1st quartile, 3rd quartile, etc, to assess out data quality.

```
lcpm <- edgeR::cpm(dge_f, log = TRUE, prior.count = 1)
summary(as.vector(lcpm))
##    
Min. 1st Qu.  Median    
Mean 3rd Qu.    
Max. 
##  -3.235   2.148   3.998   3.847   5.480  16.879
```

# Differential expression with limma-voom

* Transforms to log2-CPM with precision weights (voom())
* Fits a linear model + empirical Bayes moderation

```
obj <- readRDS("data/d1_qc_objects.rds")
dge_f <- obj$dge_f
meta <- obj$meta
mappings <- obj$mappings

design <- obj$design

v <- limma::voom(dge_f, design, plot = TRUE)
fit <- limma::lmFit(v, design)
fit <- limma::eBayes(fit, trend = TRUE)

# Contrasts
contr <- limma::makeContrasts(
  `3CTG_vs_NT` = treatment3CTG - treatmentNT,
  `20CTG_vs_NT` = treatment20CTG - treatmentNT,
  `20CTG_vs_3CTG` = treatment20CTG - treatment3CTG,
  levels = design
)

fit2 <- limma::contrasts.fit(fit, contr)
fit2 <- limma::eBayes(fit2, trend = TRUE)


```
* We use an additive model, which estimates treatment effects while controlling for baseline differences between cell lines.

* We can visualize these DE genes by a volcano plot

```
volcano_df <- res_20_vs_nt %>%
  rownames_to_column("ensembl") %>%
  mutate(sig = adj.P.Val < 0.05)

ggplot(volcano_df, aes(x = logFC, y = -log10(P.Value), color = sig)) +
  geom_point(alpha = 0.6) +
  theme_minimal() +
  labs(
    title = "limma-voom: 20CTG vs NT",
    x = "log2 fold-change",
    y = "-log10(p-value)"
  )

```
**Inference:**

We infer that the DEGs separate very well in the plot, with clear TRUE and FALSE labeled genes. The data looks great.

# Differential expression with edgeR

* In contrast to Limma, edgeR uses the following pipeline called quasi-likelihood pipeline:

* Start from raw counts in a DGEList
* Estimate dispersions
* Fit a QL GLM
* Perform QL F-tests for contrasts of interest

```
obj <- readRDS("data/d1_qc_objects.rds")
dge_f <- obj$dge_f
meta <- obj$meta
mappings <- obj$mappings

design <- obj$design

# Contrasts
contr <- makeContrasts(
  `3CTG_vs_NT` = treatment3CTG - treatmentNT,
  `20CTG_vs_NT` = treatment20CTG - treatmentNT,
  `20CTG_vs_3CTG` = treatment20CTG - treatment3CTG,
  levels = design
)

# Estimate dispersion and fit QL model
edge <- edgeR::estimateDisp(dge_f, design)
fit <- edgeR::glmQLFit(edge, design)
```

* For edgeR, it is recommended we plot a BCV variance plot.

```
plotBCV(edge)
```

**Inference:**
The x-axis represents the gene expression abundance (average log CPM), while the y-axis represents biological variability. Each black point represents a gene, with the common dispersion (red line) indicating overall variability and the trended dispersion (blue line) showing abundance-dependent variation.
The BCV plot reflects higher dispersion or more variability at low expression levels, with decreasing dispersion as expression increases, which is expected behaviour, as highly expressed genes tend to have more stable and less variable measurements. Most genes cluster around the trend line in blue. 

We can visualize these results in two ways:

1. Using a volcano plot
2. Using a heatmap

```
volcano_df <- tab_20_vs_nt %>%
  mutate(sig = FDR < 0.05)

ggplot(volcano_df, aes(x = logFC, y = -log10(PValue), color = sig)) +
  geom_point(alpha = 0.6) +
  theme_minimal() +
  labs(
    title = "EdgeR: 20CTG vs NT",
    x = "log2 fold-change",
    y = "-log10(p-value)"
  )
```
Before we plot a heatmap, we need to perform some QC:
1. First we map ensembl ids to gene ids
2. We select top hits by selecting genes with FDR< 0.05

```
top_n <- 50  # change to 25/100 as desired

top_hits_tbl <- tab_20_vs_nt_annot %>%
  arrange(FDR, PValue) %>%
  slice_head(n = top_n)

# Ensembl IDs for subsetting the matrix
top_hits_ensembl <- top_hits_tbl$ensembl

# Row labels we want to show on the heatmap
top_hits_labels <- top_hits_tbl$display_name

head(top_hits_tbl[, c("ensembl","display_name","logFC","FDR")])
```

To visualize these results, it is a good practice to visualize logCPM results and annotate the genes with the treatment condition.

```
# logCPM from counts for visualization
# logCPM for visualization
logcpm <- edgeR::cpm(counts, log = TRUE, prior.count = 1)

# Keep only genes present in the expression matrix
keep <- top_hits_ensembl %in% rownames(logcpm)

hm_mat <- logcpm[top_hits_ensembl[keep], , drop = FALSE]

# Create labels aligned to hm_mat rows
hm_labels <- top_hits_labels[keep]

# IMPORTANT: avoid duplicate rownames (HGNC symbols can repeat)
# Make labels unique while preserving readability
rownames(hm_mat) <- make.unique(hm_labels)

# Z-score per gene across samples for pattern visibility
hm_z <- t(scale(t(hm_mat)))

dim(hm_z)


meta$cellline <- as.factor(meta$cellline)
meta$treatment <- as.factor(meta$treatment)

# Set3 palettes (qualitative)
treat_levels <- levels(meta$treatment)
cell_levels  <- levels(meta$cellline)

treat_cols <- setNames(
  brewer.pal(max(3, length(treat_levels)), "Set3")[seq_along(treat_levels)],
  treat_levels
)

cell_cols <- setNames(
  brewer.pal(max(3, length(cell_levels)), "Set2")[seq_along(cell_levels)],
  cell_levels
)

ha <- HeatmapAnnotation(
  treatment = meta$treatment,
  cellline  = meta$cellline,
  col = list(
    treatment = treat_cols,
    cellline  = cell_cols
  ),
  annotation_legend_param = list(
    treatment = list(title = "Treatment"),
    cellline  = list(title = "Cell line")
  )
)

```

We can then plot the heatmap by the following code

```
col_fun <- circlize::colorRamp2(c(-2, 0, 2), c("blue", "white", "red"))

Heatmap(
  hm_z,
  col = col_fun,
  top_annotation = ha,
  show_row_names = FALSE,
  show_column_names = FALSE,
  cluster_rows = TRUE,
  cluster_columns = TRUE,
  row_title = paste0("Top ", nrow(hm_z), " genes (edgeR: 20CTG vs NT)"),
  column_title = "Samples"
)

```
**Inference**

Strong clustering by condition: We observe strong clustering by condition by the clear separation between pink annotation cyan annotation samples.

# Differential expression with DESeq2

In contrast to limma and edgeR, DESeq2 performs differential expression analysis for RNA-seq count data.

```
obj <- readRDS("data/d1_qc_objects.rds")
dge_f <- obj$dge_f
meta <- obj$meta

library(DESeq2)

count_mat <- dge_f$counts
storage.mode(count_mat) <- "integer"
stopifnot(all(colnames(count_mat) == meta$sample))

dds <- DESeqDataSetFromMatrix(
  countData = count_mat,
  colData = as.data.frame(meta),
  design = ~ cellline + treatment
)

dds <- DESeq(dds)
```
We can visualize these results using a vocalno plot

```
library(ggplot2)
library(dplyr)
library(tibble)

vol <- as.data.frame(res_20_vs_nt) %>%
  rownames_to_column("gene") %>%
  mutate(
    neglog10p = -log10(pvalue),
    direction = case_when(
      !is.na(padj) & padj < 0.05 & log2FoldChange > 0 ~ "Up",
      !is.na(padj) & padj < 0.05 & log2FoldChange < 0 ~ "Down",
      TRUE ~ "Not sig"
    )
  )

ggplot(vol, aes(log2FoldChange, neglog10p)) +
  geom_point(aes(color = direction), alpha = 0.7, size = 1.2) +
  scale_color_manual(values = c(Up = "red", Down = "blue", `Not sig` = "grey70")) +
  theme_minimal() +
  labs(title = "DESeq2: 20CTG vs NT", x = "log2 FC", y = "-log10(p)", color = NULL)
```

**Inference**

The Volcano Plot looks very similar to the plots from limma, and edgeR. However, there seems to be less outliers in the Volcano Plot as compared to edgeR. This approach shows more significant p-value hits for the extreme outliers and log-fold change is also more extreme for outliers.


# Takeaways:

1. It is good to have experience performing DE in each library. But more importantly, you must know the underlying statistics behind each library to understand when to use which.

2. Visualization of results is very important whether it is a BCV plot, heatmap or volcano plot, specifically the inference/interpretation of these plots can tell you a lot about the dataset and the analysis done on it.

Note:
1. There were no exercises in this notebook
2. Part 2 was the same as Part 1, so I just ran the code in RStudio!


