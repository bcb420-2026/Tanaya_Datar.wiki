### Overall Time Taken: 2 hrs

## Steps Completed:

## 1. Setting up the book
_**Time Taken: 15 minutes**_

1. I added the Normalization repo by the following the code below and then checked if that was successful:

```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2> git remote add external_exercise3 https://github.com/bcb420-2026/Exercise_data_normalization.git

PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2> git remote -v
external        https://github.com/bcb420-2026/Exercise_data_normalization.git(fetch)
external        https://github.com/bcb420-2026/Exercise_data_normalization.git(push)
origin  https://github.com/bcb420-2026/Tanaya_Datar.git (fetch)
origin  https://github.com/bcb420-2026/Tanaya_Datar.git (push)

```

2. I then added the repository as a subtree by the following code, and then rendered the notebook in RStudio.:

```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO> git subtree add --prefix=in_class_exercises/normalization external_exercise3 main --squash
git fetch external main
remote: Enumerating objects: 79, done.
remote: Counting objects: 100% (79/79), done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 79 (delta 23), reused 66 (delta 15), pack-reused 0 (from 0)
Unpacking objects: 100% (79/79), 387.07 KiB | 815.00 KiB/s, done.
From https://github.com/bcb420-2026/Exercise_data_normalization
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> external/main
Added dir 'HW2/in_class_exercises/using_geometadb'
```
# Introduction to Normalization

Technical variation caused during sequencing like different sequencing depths, batch effects, gene length and GC content biases can affect our read counts. Hence, performing normalization is neccessary for reducing technical variation while leaving biological variation intact.

# Visualization of Pre-Normalization Data

We can visualize our data using two plots:

1. Box Plots
2. Density Plots

### Box Plots

We can generate a box plot using the library `tidyverse`

```
plot_box <- function(mat, main = "", ylab = "log2(counts+1)") {
  df <- as.data.frame(mat)
  df_long <- df |>
    mutate(gene = rownames(df)) |>
    pivot_longer(-gene, names_to = "sample", values_to = "value") |>
    mutate(value = log2(value + 1))

  ggplot(df_long, aes(x = sample, y = value)) +
    geom_boxplot(outlier.size = 0.2) +
    theme_bw() +
    theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1)) +
    labs(title = main, x = "Sample", y = ylab)
}

plot_box(x[,2:ncol(x)])
```

**Inference**

From our pre-normalized box plot we can infer:

* The range of log-normalized counts is not consistent across samples. 
* There are some genes with high expression (as indicated by the black dots).

### Density Plot

We can generate a density plot following the code below:

```
plot_density <- function(mat, main = "") {
  df <- as.data.frame(mat)
  df_long <- df |>
    mutate(gene = rownames(df)) |>
    pivot_longer(-gene, names_to = "sample", values_to = "value") |>
    mutate(value = log2(value + 1))

  ggplot(df_long, aes(x = value, colour = sample)) +
    geom_density() +
    theme_bw() +
    labs(title = main, x = "log2(counts+1)", y = "Density") +
    guides(colour = "none")
}

plot_density(x[,2:ncol(x)])
```

**Inference**

From our pre-normalized density plots we can infer:

* The peak from ~0 to ~2 indicates that most genes tend to lie in this range.
* However, we notice that this data does not seem to be normally distributed, as it seems to be biased towards the left side, instead of a bell shape curve. The distribution does not seem centered.

This motivates us to normalize our data.

### Normalization Methods

1. Trimmed Mean of M-values (TMM) implemented in the edgeR package

Reasons to use TMM normalization method:

- This method is based on the hypothesis that most genes are not differentially expressed, which aligns with the expectations of our dataset.

- TMM accounts for library size differences and corrects for composition bias, ensuring that expression comparisons across samples are accurate and not skewed by technical variation. 


```
library(edgeR)

dge <- DGEList(counts = counts)
dge <- calcNormFactors(dge, method = "TMM")
logcpm <- cpm(dge, log = TRUE, prior.count = 1)
```

2.  Size Factors implemented in DESEQ2 package

This method finds what “most genes” are doing compared to a typical sample. It adjusts each sample so that the median gene looks the same in all samples.

```
library(DESeq2)

dds <- DESeqDataSetFromMatrix(countData = counts, colData = meta, design = ~ condition)
dds <- estimateSizeFactors(dds)

norm_counts <- counts(dds, normalized = TRUE)
```

***
# Worked Examples

# Interpreting the pre-normalization plots

1. Box Plot:

* The range of log-normalized counts is not consistent across samples. 
* There are some genes with high expression (as indicated by the black dots).

2. Density Plot:

* The peak from ~0 to ~2 indicates that most genes tend to lie in this range.
* However, we notice that this data does not seem to be normally distributed, as it seems to be biased towards the left side, instead of a bell shape curve. The distribution does not seem centered.

This motivates us to normalize our data.

# Interpreting the post-normalization plots

When we filter out our lowly-expressed genes, we see better results:

1. Box Plot:

By our comparing our post-normalized box plots to our pre-normalized box plots we can infer:

* The range of log-normalized counts is now consistent across all samples.
* The median values per sample (thick black line in each box), aligns with median value across all samples.
* The y-axis ranges changes from ~0-22 to ~0-15.

2. Density Plot

By our comparing our post-normalized density plots to our pre-normalized density plots we can infer:

* The data is now bell-shaped, and we can infer it is normally distributed now.
* The peak from ~2 to ~7 indicates that most genes tend to lie in this range.

3. MDS Plot

**Inference**

* The conditions tend to cluster well together, and we can see no obvious outliers.


***

# Peforming Normalization

1. Using the TMM method via edgeR

```
dge- DGEList(counts = x[,2:ncol(x)],group = sample_data$patient)
dge_filtered <- dge[filterByExpr(dge),]
dge_filtered  <- calcNormFactors(dge_filtered , method = "TMM")
norm_cpm <- cpm(dge_filtered , log = FALSE, prior.count = 1)

```

2. Using Sizefactor method via DESEQ2


```
counts <- x[,2:ncol(x)]

keep <- rowSums(counts >= 10) >= 2
counts_filtered <- counts[keep, ]

dds <- DESeqDataSetFromMatrix(countData = counts_filtered, 
                              colData = sample_data,
                              design = design)

dds<- estimateSizeFactors(dds)

norm_counts <- counts(dds, normalized = TRUE)

```

# Exercises

These exercises are the same exercises as identifier mapping. 
See the solutions [here](https://github.com/bcb420-2026/Tanaya_Datar/wiki/Journal-Entry-%E2%80%90-Identifier-Mapping#61-exercise-1-gse119732).

# Takeaways:

1. Generating pre-normalization plots can help you understand the distribution of data and thresholds for normalization.
2. Post-normalization plots can help verify if normalization was performed correctly.
3. Performing normalization is almost always neccessary to get rid of technical variation.

