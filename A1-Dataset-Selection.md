## Time Taken To Find a Dataset: 
_Start Date:_ 28th January, 2026

_End Date:_ 3rd February, 2026

## Requirements for Dataset:
These are the requirements I took into consideration when choosing a dataset:

_1. Bulk RNA-seq:_
These datasets are much smaller and easier to handle.

_2. Good coverage:_ Needs to have >10,000 genes.

_3. Not older than ten years:_ This ensures this data is not outdated/ uses recent/ novel techniques.

_4. Collected under interesting conditions:_ This ensures we can analyze the dataset under different conditions.

_5. Contains at least 2 classes, or conditions:_ This ensures we can perform differential expression calculation.

_6. Can be mapped to unique human gene identifiers_: This ensures we can use biomaRT, and these genes exist in databases.

## Area of Interest:
I am interested in cancer research, specifically brain cancers, which is why medulloblastoma which is a pediatric brain cancer, was a potential area of interest.
Additionally, I have worked with scRNA-seq data of medulloblastoma, and bulk-RNA seq for other organisms, so this was a opportunity to apply my knowledge of bulk RNA-seq on cancer data.

## Performing the search:
I utilized the Gene Expression Omnibus ([GEO](https://www.ncbi.nlm.nih.gov/geo/)) to search for potential datasets.

I followed the GEO Exploration R Notebook Assignment steps, and searched for keywords I was interested in.

I searched for "medulloblastoma RNA-seq" on GEO.

## Available Datasets:
These were the datasets that returned on querying the database with "medulloblastoma RNA-seq" on GEO, which seemed of interest to me:

1. GSE253557
2. GSE238195
3. GSE229150 


## Investigating the Datasets:

1. GSE253557

This dataset was scRNA-seq and had a large number of samples and a large matrix, and hence I rejected this dataset.

2. GSE238195

I read the brief summary of the paper, and they mentioned the paper uses "immunopeptidome profiling" which meant they're primarily doing proteomics/mass spectrometry with RNA-seq as a complement. I wanted a paper whose primary focus was RNA-seq, and so I rejected this dataset.

3. GSE229150 

This paper seemed to fit the requirements, and after reading the brief summary, the experiment seemed simple to understand.
I decided to investigate this a little further.

## Checking the Dataset:

## 1. Reading the paper
I read the associated paper with this dataset.  Here is what I found of interest:
- The paper focuses on the BMP signaling pathway, which is straightforward, and more simple as compared to the MYC pathway.
- This dataset has 30 samples, with 4 different cell lines. The paper deals with BMP7 treatment vs. PBS controls experiments.
- The paper was asking interesting questions such as investigating cancer stem cell capacity vs. cell death and a feedback loop mechanism.

## 2. Reading the supplementary data/paper
I read the supplementary material to understand the paper's methods. Here is what I found:
- They aligned against the human genome GRCh38
- They performed differential gene expression analysis by DESeq2
- They did not exclude any samples from their data.

## 3. Verifying Dataset requirements
I verified some requirements from the GEO page of GSE229150.

1. I confirmed it was bulk-RNA seq, which I could tell from the sample names CHLA01-BMP1, CHLA01-BMP2, CHLA01-BMP3 showing the individual replicates and not the cells.

2. The paper was published on Mar 28, 2025, and the dataset was available in 2023,  which was recent.

3. The paper uses Illumina NovaSeq 6000 which is a state of the art, whole transcriptome sequencing platform.

4. This dataset deals with Homo sapiens ONLY.

5. This dataset has 3 biological replicates per condition.


## 4. Downloading the dataset

I then downloaded the file from GEO, and using a docker container, performed some initial analysis to get to know the dataset better:

Downloading the Dataset:

```
# Install packages
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("GEOquery")

library(GEOquery)

# Download series information
gse <- getGEO("GSE229150", GSEMatrix = TRUE)

# Get supplementary files
getGEOSuppFiles("GSE229150")

# Untar the RAW file
untar("./GSE229150/GSE229150_RAW.tar", exdir = "./GSE229150")

# List what's inside
files <- list.files("./GSE229150", pattern = "\\.txt|\\.gz")
files
```

I then analyzed the dimensions of the dataset:

```
sample1 <- read.table(gzfile("./GSE229150/GSM7155987_CHLA01-BMP1.txt.gz"), 
                      header = TRUE, 
                      sep = "\t")

# Look at structure
print("Column names:")
print(colnames(sample1))

print("First few rows:")
print(head(sample1))

print("Dimensions:")
print(dim(sample1))

print("Summary of count column (last column):")
print(summary(sample1[, ncol(sample1)]))

```
I got the following output:


```
print("Column names:")
[1] "Column names:"
> print(colnames(sample1))
[1] "Geneid"                                          
[2] "Chr"                                             
[3] "Start"                                           
[4] "End"                                             
[5] "Strand"                                          
[6] "Length"                                          
[7] "gene_name"                                       
[8] "UG.3028.CHLA01.BMP1Aligned.sortedByCoord.out.bam"
> 
> print("First few rows:")
[1] "First few rows:"
> print(head(sample1))
             Geneid
1 ENSG00000281764.1
2 ENSG00000281299.1
3 ENSG00000281518.2
4 ENSG00000281876.1
5 ENSG00000281316.1
6 ENSG00000281877.2


> print("Dimensions:")
[1] "Dimensions:"
> print(dim(sample1))
[1] 66023     8
> 
> print("Summary of count column (last column):")
[1] "Summary of count column (last column):"
> print(summary(sample1[, ncol(sample1)]))
     Min.   1st Qu.    Median      Mean   3rd Qu.      Max. 
      0.0       0.0       0.0     347.3       9.0 2242163.0 
```
What I inferred from this:
1. 66,023 genes detected; which suggest high coverage!
2. We have Gene Identifiers: Ensembl IDs and gene symbols.

Additionally, I looked through each sample file, and saw that each of them had exactly 66,023 genes.

Hence this dataset ticked all my boxes:
1. Bulk RNA-seq
2. Recent Paper
3. Homo Sapiens
4. Good coverage
5. Area of interest
6. Contains 3+ more conditions.

## Feedback:
I posted my dataset GSE229150 on the [Student Wiki Page](https://github.com/bcb420-2026/Student-wiki/wiki) on the 1st of February,2026.

The Professor responded with the following response:
✓ Looks good - but this dataset is a little messy. there is no one file with all counts across the experiment. Instead they are embedded in each individual sample and will need to be collated. Doable but an extra step.

On Monday, 2nd February, 2026, I read this comment, looked at my files once again, and tried to write sample code to see if the columns of data expression from various samples can be collated. I estimated it was a doable task probably take ~20 minutes, which will be easy to do. I was happy with my dataset, and hence I was willing to put in that extra ~20 minutes for this dataset, and decided to proceed.

On Wednesday, 3rd February, 2026, I double-checked with the Professor, and she said I can proceed with this dataset.

## Final Selection:
The dataset I selected is [GSE229150](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE229150).

## Takeaways:
* As Professor Ruth and the TAs mentioned, dataset selection takes far more time than anticipated. It is a bunch of trial and error, for which you need patience and dedicated time to research.

* I thought I could finish this in an hour, but this took me ~ 3 days to be 100% confident in my dataset.
