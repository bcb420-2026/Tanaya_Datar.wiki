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

```
fetch_geo_supp(gse = "GSE233947")
fetch_geo_supp(gse = "GSE119732")

```
- We then retrieve supplementary files for these GEO IDs.

### 3. Why identifiers are messy

Notes:
- The version numbers .9, .10 need to be stripped when mapping
- One-to-many mappings means that one ID can map to many symbols
- Depending on whether you use Grch38 vs Grch37/ other genome builds, mappings can differ.
- Best practice: keep the stable ID as the key and add symbols as annotation columns.

### 4. biomaRt

Motive: Understanding how to use biomaRt to translate identifiers ( e.g. Ensembl gene IDs) into human-readable annotations (e.g. HGNC gene symbols) by querying the Ensembl database, and then joining those annotations back onto your analysis matrix.

Notes:

- Like SQL, the flow of data query is like: Mart → Dataset → Filters (inputs) → Attributes (outputs) → getBM() → merge

```
library(biomaRt)
```
- This is the main library, that gives us access to ENSEMBL's database via R.

```
listMarts()
```
- This lists the different types of databases(ENSEMBL_MART_ENSEMBL, ENSEMBL_MART_MOUSE, ENSEMBL_MART_SNP, ENSEMBL_MART_FUNCGEN)
```
 ensembl <- useMart("ensembl")
```
- We select the gene database for our exploration.
```
ensembl <- useDataset("hsapiens_gene_ensembl", mart = ensembl)

```
- We select homo sapiens as our organism of interest.

```
all_filters[grep(all_filters$name, pattern = "ensembl_gene"), ]

```
- We then select the filter as ensembl gene, as those are our initial identifiers.

```
searchAttributes(ensembl, "hgnc")

```
- We then select what we are interested in getting back which are the gene symbols.
- We are looking for "hgnc_symbol".

```
strp_ensembl_version <- function(x) sub("\\..*$", "", x)
ids <- c("ENSG00000141510.17", "ENSG00000157764.2")
ids_clean <- strip_ensembl_version(ids)
ids_clean

```
- Before we query, we need to strip off the version of the identifiers to avoid confusion when mapping.





## New Learnings:


## Final Thoughts:
