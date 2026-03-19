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

1. Box Plots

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

2. Density Plot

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






