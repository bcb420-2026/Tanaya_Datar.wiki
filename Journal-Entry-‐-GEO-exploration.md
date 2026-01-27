## Overall Time Taken: 1.5 hrs

## STEPS Completed:

## 1. Setting up the book
_**Time Taken: 30 minutes**_

1. I went to the location of my cloned repo:

```
cd '.\OneDrive - University of Toronto\4Y\4W\BCB420\REPO'
```
2. I added the repo to mine by the following code and then checked if that was successful:

```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2> git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git

PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2> git remote -v
external        https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git (fetch)
external        https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git (push)
origin  https://github.com/bcb420-2026/Tanaya_Datar.git (fetch)
origin  https://github.com/bcb420-2026/Tanaya_Datar.git (push)

```

3. I then added the repository as a subtree by the following code:

```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO> git subtree add --prefix=HW2/in_class_exercises/using_geometadb external main --squash
git fetch external main
remote: Enumerating objects: 79, done.
remote: Counting objects: 100% (79/79), done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 79 (delta 23), reused 66 (delta 15), pack-reused 0 (from 0)
Unpacking objects: 100% (79/79), 387.07 KiB | 815.00 KiB/s, done.
From https://github.com/bcb420-2026/Exercise_Finding_Expression_data
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> external/main
Added dir 'HW2/in_class_exercises/using_geometadb'
```
4. I then opened this book via docker in terminal using the following steps, followed by logging into RStudio with the credentials:

```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:/Users/Tanaya/OneDrive - University of Toronto/4Y/4W/BCB420/REPO/HW2:/home/rstudio" risserlin/bcb420-base-image:winter2026
```

5. To check if my location was correct I ran the following code in RStudio: 

```
> getwd()
[1] "/home/rstudio"
> setwd("/home/rstudio/in_class_exercises/using_geometadb")
> getwd()
[1] "/home/rstudio/in_class_exercises/using_geometadb"
> 

```

7. Then I rendered the book, which took around 15 minutes for it to be completely rendered.

```
bookdown::render_book(".")
Rendering book in directory '.'


processing file: geometadb-tutorial.Rmd

```
## Errors:

1. When I used this to open a docker container:
```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v C:\bcb420_quiz:/home/rstudio/projects risserlin/bcb420-base-image:winter2026

```
and in RStudio I did this:
```
setwd("HW2/in_class_exercises/using_geometadb")
```

However, 
My docker code has 
C:\bcb420_quiz:/home/rstudio/projects

You mounted your local folder C:\bcb420_quiz into the container as /home/rstudio/projects
That means, inside Docker, your repo lives at /home/rstudio/projects

I want to access HW2. My HW2 is not at /home/rstudio/projects, but I want it to be there: /home/rstudio/projects/HW2/in_class_exercises/using_geometadb

Instead I run:
```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2":/home/rstudio risserlin/bcb420-base-image:winter2026
```


2. When I ran the code above I got an error:
```
PS C:\Users\Tanaya> docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2":/home/rstudio risserlin/bcb420-base-image:winter2026
docker: invalid reference format

Run 'docker run --help' for more information
PS C:\Users\Tanaya> docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2:/home/rstudio risserlin/bcb420-base-image:winter2026
docker: invalid reference format

Run 'docker run --help' for more information
PS C:\Users\Tanaya> docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v 'C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2':/home/rstudio risserlin/bcb420-base-image:winter2026
docker: invalid reference format

Run 'docker run --help' for more information
PS C:\Users\Tanaya>

```
As terminal does not like backslashes and single '', we run this which works, note the "-v":

```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:/Users/Tanaya/OneDrive - University of Toronto/4Y/4W/BCB420/REPO/HW2:/home/rstudio" risserlin/bcb420-base-image:winter2026
````

## 2. Book Notes
_**Time Taken: 1 hour**_

To view the book, navigate in RStudio to docs/index.html

### 1.1.  Chapter Overview
Notes:
- GEOmetadb is an R/Bioconductor package that provides a local, SQLite database version of NCBI’s Gene Expression Omnibus (GEO) metadata.
- Key part here is the metadata: which tells us information about the samples(e.g. age of mice, sex of mice, etc)

### 2. GEO Datatypes
Notes:
- This [source](https://www.ncbi.nlm.nih.gov/geo/info/overview.html) was great to nderstand the different related entities in GEO.
- GSE — Series: links related samples and describes the study; may include archives of raw/processed files.
- GSM — Sample: per‑sample description and data; each GSM belongs to exactly one platform (GPL).
- GPL — Platform: array/sequencer description; many GSMs can map to a single GPL.
- GDS — Dataset: curated collections of comparable samples on the same platform with uniform processing.

### 3. Setting up GEOmetadb
Notes:
- 3.1 . I installed BioCManager, GEOmetadb, DBI, RSQLite, dplyr, gglpto2 in R.
- 3.2. I got the SQLite database by following the code in book.
- 3.3. I then connected to the database.  This created a con variable in my global environment in R.
- 3.4 I then explored this global variable con in R, by viewing its columns, rows, and using head() and tail().

### 4. Exploring Platforms (GPL)
Notes:
- 4.0. On running the code in markdown, I see that there are 25800 platforms that GEO hosts, and has 19 technologies(e.g. Illumina). We generate a bar plot. where each bar represents a technology type used in GEO platforms. The length of the bar = number of platforms of that technology.
- 4.1.  Running the code that restricts to humans, generates a bar plot for when we count the number of platforms for each technology that are exclusively human and human samples. The plot shows us the how All species, contains human, and only human differs for each technology.

### 5. Finding Datasets of Interest
Notes:
- The goal is to find a dataset of RNA-seq, human, recent (last ~3 years), and with sufficient samples.
- 5.1 . I filter for RNA-seq, which returns 61489 entries
- 5.2. I then filter for species Homo sapiens and the date ~2022, which returns us 3202 entries.
- 5.3. I then filter for a specific tissue, here ovarian, and get 27 entries which match all of the parameters. I can see the names of the paper associated with each dataset and their GSE.
- 5.4. I then preview the filenames associated with each dataset.
- 5.5 I then filter the available datasets for certain number of sample here more than 6, and we get 8 such entries which match all of the parameters.

### 6. Exercises

The code I ran to extract this data, and then analyzed the rs dataframe.

```
gse_ids <- c("GSE201427","GSE166530","GSE162183","GSE186458")

sql <- paste0("
SELECT *
FROM gse
WHERE gse IN ('", paste(gse_ids, collapse = "','"), "')
")

rs <- dbGetQuery(con, sql)
rs

```

1. GSE IDs: “GSE201427”
* Description of dataset: SF3B1 promotes glycolysis and tumor malignancy through splicing-independent activation of HIF1α
* Technology: Expression profiling by high throughput sequencing
* Platform: Illumina HiSeq 4000
* Disease/ Model: Homo Sapiens
* Sample Number: 8 
* Control Number: 3
* Disease Number: 5


2. GSE IDs: “GSE166530”
* Description of dataset: Deciphering the host transcriptional response to SARS-CoV-2 infection
* Technology: Expression profiling by high throughput sequencing
* Platform: Illumina NovaSeq 6000
* Disease/ Model: Homo Sapiens
* Sample Number: 41
* Control Number: 5
* Disease Number: 36

3. GSE IDs: “GSE162183”
* Description of dataset: Single cell transcriptional zonation of human psoriasis whole skin
* Technology: Expression profiling by high throughput sequencing
* Platform: Illumina NovaSeq 6000
* DataType: scRNA-seq
* Disease/ Model: Homo Sapiens
* Sample Number: 6
* Control Number: 3
* Disease Number: 3

4. GSE IDs: “GSE186458”
* Description of dataset: A human DNA methylation atlas reveals principles of cell type-specific methylation and identifies thousands of cell type-specific regulatory elements
* Technology: Methylation profiling by high throughput sequencing
* Platform: Illumina NovaSeq 6000
* Disease/ Model: Homo Sapiens
* Sample Number: 305
* All samples are healthy samples.


5.  When I query for GSE264108 the table dataSET states there is no data avaliable.

```
> sql <- paste("SELECT * FROM gse WHERE gse.gse = 'GSE264108'")
> (dataSET <- dbGetQuery(con, sql))
 [1] ID                   title                gse                  status              
 [5] submission_date      last_update_date     pubmed_id            summary             
 [9] type                 contributor          web_link             overall_design      
[13] repeats              repeats_sample_list  variable             variable_description
[17] contact              supplementary_file  
<0 rows> (or 0-length row.names)

```
This could be because GEOmetadb is not up to date with this new dataset or this could be a preprint paper/ private data.

When I manually [queried](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE264108) GSE264108 in the GEO database, it says the paper was published in January 25,2025 so this tells me that maybe GEOmetadb is not updated with recent releases.
This paper deals with Homo Sapiens, bulk RNA-seq, Illumina HiSeq 2500 (Homo sapiens),Expression profiling by high throughput sequencing and has 14 samples, 7 healthy and 7 diseased.


## New Learnings:
1. How to add a subtree to your repository, and render a book in R studio.
2. How to query via SQL using a R package.
3. How to search for datasets in R without manually searching in GEO


## Final Thoughts:
1. You should have an estimate of how long something will take based on file size. As the book was large, it is expected to take 10 + minutes.
Have patience, and do not immediately assume something is wrong.
2. I need to learn the code to search for databases and practice by SQL

