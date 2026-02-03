## Overall Time Taken: 1.5 hrs

## STEPS Completed:

## 1. Setting up the book
_**Time Taken: 30 minutes**_


## 2. Book Notes
_**Time Taken: 1 hour**_

To view the book, navigate in RStudio to docs/index.html

### 1. What is identifier mapping?
Notes:
1.1

- Translating between different ways of naming the same biological entity is called identifier mapping.
- For example, when we map an ENSEMBL gene ID to a gene symbol HGNC

### 2. Getting data from GEO
Notes:
```
> library(GEOquery)
```
- We first install library GEOquery, which automatically pulls other libraries like Biobase, BiocGenerics.

```
options('download.file.method.GEOquery'='auto')
options('GEOquery.inmemory.gpl'=FALSE)
```
- Then we configure the GEOquery options to choose the autodownload mode.

```
source("./fetch_geo_supp.R")
```
- This selects R script that contains the function fetch_geo_supp().





## New Learnings:


## Final Thoughts:
