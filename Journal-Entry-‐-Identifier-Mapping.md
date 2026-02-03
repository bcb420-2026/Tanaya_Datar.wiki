## Overall Time Taken: 1.5 hrs

## STEPS Completed:

## 1. Setting up the book
_**Time Taken: 30 minutes**_

1. I went to the location of my cloned repo:
```
cd '.\OneDrive - University of Toronto\4Y\4W\BCB420\REPO'
```
2. I added the repo to mine by the following code and then checked if that was successful
```
git remote add external_exercise2 https://github.com/bcb420-2026/Exercise_identifier_mapping.git
git remote -v
```
3. I added the repo to mine by the following code and then checked if that was successful:
```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO> git subtree add --prefix=in_class_exercises/id_mapping external_exercise2 main --squash

```
NOTE: Here notice how I am adding the subtree to the toplevel of the tree i.e. at REPO. Hence creating a directory like HW3, and creating opening a container from that will not get the subtree data. See in step4 the docker container's location is from REPO not REPO/HW3

4. I then opened this book via docker in terminal using the following steps, followed by logging into RStudio with the credentials:
```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:/Users/Tanaya/OneDrive - University of Toronto/4Y/4W/BCB420/REPO:/home/rstudio" risserlin/bcb420-base-image:winter2026
```

5. To check if my location was correct I ran the following code in RStudio, and then rendered the book:
```
> getwd()
[1] "/home/rstudio"
> setwd("in_class_exercises/id_mapping")
> getwd()
[1] "/home/rstudio/in_class_exercises/id_mapping"
> bookdown::render_book(".")
```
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

```
map <- getBM(
  attributes = c("ensembl_gene_id", "hgnc_symbol"),
  filters = "ensembl_gene_id",
  values = ids_clean,
  mart = ensembl
)

```
- We then query our identifiers to get the associated gene symbols, from the ensembl gene database.

```
saveRDS(map, "id_conversion.rds")

```
- We then cache the result, as biomaRt queries are slow, and querying takes time.

```
df <- tibble(
  ensembl_gene_id = ids_clean,
  value = c(1, 2)
)

left_join(df, map, by = "ensembl_gene_id")

```
- We then merge our results back with our original matrix. This gives our ids biological meaning.

###5. Worked Examples
Notes:
- This is a worked example of GSE233947.
- It uses all the steps listed above and some also shows the preview of some tables
- After mapping you can see how these identifiers have changed to their respective gene symbols.

###6. Exercises

# 6.1 Exercise 1: GSE119732

TO DO:

* Extract the first 20 IDs.
* Count how many contain a ..
* Create a new column with versions stripped.
* Map the identifiers to HGNC symbols.

I followed the steps in the markdown with the code below:

1. I fetched the data of GSE119732, and read the files.
```
source("./fetch_geo_supp.R")
fetch_geo_supp(gse = "GSE119732")

path <- file.path("data", "GSE119732")
files <- list.files(path, pattern = "\\.txt.gz$|\\.tsv.gz$|\\.csv.gz$",
                    full.names = TRUE, recursive = TRUE)
x <- readr::read_tsv(files[1], show_col_types = FALSE)
```

2.  I extracted the first 20 ids:
```
ids <- x[[1]][1:20] |> as.character()
sum(grepl("\\.", unlist(ids)))
```
3. I then created a column and mapped the ids back:

```
strip_ensembl_version <- function(x) sub("\\..*$", "", x)
df$ensembl_id_clean <- strip_ensembl_version(df[[1]])

library(biomaRt)

ensembl <- useMart("ensembl", dataset = "hsapiens_gene_ensembl")

map <- getBM(
  attributes = c("ensembl_gene_id", "hgnc_symbol"),
  filters    = "ensembl_gene_id",
  values     = df$ensembl_id_clean,
  mart       = ensembl
)

```


# 6.2 Exercise 2: GSE122380

Similarly, following the same steps as before, I followed this pipeline:

```
source("./fetch_geo_supp.R")
fetch_geo_supp(gse = "GSE122380")

path <- file.path("data", "GSE122380")
files <- list.files(path, pattern = "\\.txt.gz$|\\.tsv.gz$|\\.csv.gz$",
                    full.names = TRUE, recursive = TRUE)
x <- readr::read_table(files[1], show_col_types = FALSE)


x <- x[1:20, ]
strip_ensembl_version <- function(x) sub("\\..*$", "", x)
x$ensembl_gene_id <- strip_ensembl_version(x$Gene_id)


ensembl <- useMart("ensembl")
datasets <- listDatasets(ensembl)
human <- datasets[grep(datasets$dataset, pattern = "hsapiens"), ]
ensembl <- useDataset("hsapiens_gene_ensembl", mart = ensembl)

map <- getBM(
  attributes = c("ensembl_gene_id", "hgnc_symbol"),
  filters = "ensembl_gene_id",
  values = unlist(x$ensembl_gene_id),
  mart = ensembl
)

x <- x %>%
    left_join(map, by = "ensembl_gene_id") %>%
    dplyr::select(Gene_id, hgnc_symbol, everything())
```
This file is a raw counts file.

6.3. Yes, I can use the worked example for this, with some tweaks. I would change the column names, queried identifier, etc.


## New Learnings:
1. The location of the subtree + location of opening the docker container need to be the same; as the subtree always gets added to the toplevel of the tree.
So either add the subtree from the new directory:
```
git subtree add --prefix=HW3/in_class_exercises/id_mapping external_exercise2 main --squash
```

So that your structure is 
REPO/
└── HW3/
    └── in_class_exercises/
        └── id_mapping/

OR

Change Docker to mount at REPO not HW3
```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz ^
-v "C:/Users/Tanaya/OneDrive - University of Toronto/4Y/4W/BCB420/REPO:/home/rstudio" ^
risserlin/bcb420-base-image:winter2026
```
2. How to use biomaRT to map identities.


## Final Thoughts:
1. It is important to learn how to seamlessly use git, docker and Rstudio and know how to add subtrees at the correct root location.

