## **Why do we pre-filter the GMT file?**

Prior to performing the thresholded enrichment analysis, the GMT gene set file was pre-filtered to include only pathways containing between 15 and 100 genes. Pre-filtering removes very small or very large gene sets that are often uninformative and ensures that multiple hypothesis testing correction is applied only to relevant pathways, resulting in more statistically robust enrichment results. This filtering was performed by calculating gene set sizes from the Bader Lab GMT file and retaining only those gene sets within the specified size range using a custom R function. The resulting filtered GMT file was then used as the input for the enrichment analysis. 

***
## **Code used to filter**

```
library(GSA)

# Function to filter GMT gene sets by a size range
filter_genesets_range <- function(genesets, min_size = 15, max_size = 100, output_file){
  
  # calculate geneset sizes
  gs_sizes <- sapply(genesets$genesets, length)
  
  # identify genesets within range
  keep <- which(gs_sizes >= min_size & gs_sizes <= max_size)
  
  # filter genesets
  filtered_genesets <- genesets
  filtered_genesets$genesets <- genesets$genesets[keep]
  filtered_genesets$geneset.names <- genesets$geneset.names[keep]
  filtered_genesets$geneset.descriptions <- genesets$geneset.descriptions[keep]
  
  # convert to data frame for writing
  collapsed_genesets <- data.frame(
    name = filtered_genesets$geneset.names,
    description = filtered_genesets$geneset.descriptions
  )
  
  collapsed_genesets$genes <- unlist(
    lapply(filtered_genesets$genesets, function(x) paste(x, collapse = "\t"))
  )
  
  # write filtered GMT file
  write.table(
    collapsed_genesets,
    file = output_file,
    quote = FALSE,
    sep = "\t",
    row.names = FALSE,
    col.names = FALSE
  )
  
  return(filtered_genesets)
}


# Load GMT file
genesets_baderlab <- GSA.read.gmt("Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt")

# Filter gene sets between 15 and 100 genes
filtered_genesets_15_100 <- filter_genesets_range(
  genesets = genesets_baderlab,
  min_size = 15,
  max_size = 100,
  output_file = "Human_GOBP_symbol_15_100_thresholded.gmt"
)

```

## **Checking if the correct GMT file was produced**

```
> filtered_sets <- GSA.read.gmt("Human_GOBP_filtered_15_100.gmt")

> head(filtered_sets$geneset.names)
[1] "HALLMARK_PI3K_AKT_MTOR_SIGNALING%MSIGDBHALLMARK%HALLMARK_PI3K_AKT_MTOR_SIGNALING"
[2] "HALLMARK_WNT_BETA_CATENIN_SIGNALING%MSIGDBHALLMARK%HALLMARK_WNT_BETA_CATENIN_SIGNALING"
[3] "HALLMARK_HEDGEHOG_SIGNALING%MSIGDBHALLMARK%HALLMARK_HEDGEHOG_SIGNALING"
[4] "HALLMARK_CHOLESTEROL_HOMEOSTASIS%MSIGDBHALLMARK%HALLMARK_CHOLESTEROL_HOMEOSTASIS"
[5] "HALLMARK_TGF_BETA_SIGNALING%MSIGDBHALLMARK%HALLMARK_TGF_BETA_SIGNALING"
[6] "HALLMARK_IL6_JAK_STAT3_SIGNALING%MSIGDBHALLMARK%HALLMARK_IL6_JAK_STAT3_SIGNALING"


> head(filtered_sets$geneset.names)
[1] "HALLMARK_PI3K_AKT_MTOR_SIGNALING%MSIGDBHALLMARK%HALLMARK_PI3K_AKT_MTOR_SIGNALING"
[2] "HALLMARK_WNT_BETA_CATENIN_SIGNALING%MSIGDBHALLMARK%HALLMARK_WNT_BETA_CATENIN_SIGNALING"
[3] "HALLMARK_HEDGEHOG_SIGNALING%MSIGDBHALLMARK%HALLMARK_HEDGEHOG_SIGNALING"
[4] "HALLMARK_CHOLESTEROL_HOMEOSTASIS%MSIGDBHALLMARK%HALLMARK_CHOLESTEROL_HOMEOSTASIS"
[5] "HALLMARK_TGF_BETA_SIGNALING%MSIGDBHALLMARK%HALLMARK_TGF_BETA_SIGNALING"
[6] "HALLMARK_IL6_JAK_STAT3_SIGNALING%MSIGDBHALLMARK%HALLMARK_IL6_JAK_STAT3_SIGNALING"

> head(filtered_sets$genesets[[1]])
[1] "PTEN"       "PRKAG1"     "SLA"        "ECSIT"      "HEL-S-125m" "RPTOR"

> sizes <- sapply(filtered_sets$genesets, length)

> min(sizes)
[1] 15

> max(sizes)
[1] 100

```