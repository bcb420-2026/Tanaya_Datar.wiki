##  The Issue:
The GSE229150 dataset was obtained from the Gene Expression Omnibus (GEO) 
database using the GEOquery Bioconductor package. The raw data consisted of 
30 individual feature counts output files (one per sample) compressed in the 
GSE229150_RAW.tar archive, instead of one unified count matrix. Each file contained gene-level read counts for 66,023 annotated genes quantified against the human reference genome GRCh38. 

This was further highlighted by the Professor, by this comment on the Student Wiki Page:
✓ Looks good - but this dataset is a little messy. there is no one file with all counts across the experiment. Instead they are embedded in each individual sample and will need to be collated. Doable but an extra step.

## Plan of Action:

In order to obtain one unified count matrix across all samples, I collated all 30 files by:

1. Reading each feature counts file to extract the count column
2. Verifying gene identifier (ENSEMBL ID) consistency across samples
3. Combining count columns into a single data frame with genes as rows and samples as columns.

This collation process transformed 30 separate files into a 66,023 × 30 count matrix, with Ensembl gene IDs and gene symbols from the original dataset.

## Code:

In order to collate these files, I wrote code using the R basics material to loop over each of the 30 files, extract the columns, and add to a data frame.

```
# Installing GEOquery to extract the dataset
if (!requireNamespace("GEOquery", quietly = TRUE))
    BiocManager::install("GEOquery")
library(GEOquery)

# Querying our dataset of interest.
gse <- getGEO("GSE229150", GSEMatrix = TRUE)

# Accessing each individual file in the .raw
getGEOSuppFiles("GSE229150")
list.files("./GSE229150")

# Untar the RAW file
untar("./GSE229150/GSE229150_RAW.tar", exdir = "./GSE229150")

# Check each sample name matches the test conditions
files <- list.files("./GSE229150", pattern = "\\.txt|\\.gz")
files

# Reading in one sample file
first_file <- read.table(gzfile("./GSE229150/GSM7155987_UG-3028-CHLA01-BMP1Aligned.sortedByCoord.out_gene.featureCounts.txt.gz"), 
                      header = TRUE, 
                      sep = "\t")


# Investigating the structure of these files:
print(colnames(first_file))
>
[1] "Geneid"                                          
[2] "Chr"                                             
[3] "Start"                                           
[4] "End"                                             
[5] "Strand"                                          
[6] "Length"                                          
[7] "gene_name"                                       
[8] "UG.3028.CHLA01.BMP1Aligned.sortedByCoord.out.bam"

print(dim(first_file))

>  66023     8
```
I created a base data frame, where I would add of these columns to, and then looped over each of the 30 files, to systematically add each column.

```
# Initialize our base count_matrix and keep the original ENSEMBL IDs and HGNC symbols
count_matrix <- data.frame(
    Geneid = first_file$Geneid,
    gene_name = first_file$gene_name
)

# Looping over each file
for (i in 1:length(files)) {
    
    # Read each file
    temp <- read.table(
        gzfile(files[i]),
        header = TRUE,
        sep = "\t",
        comment.char = "#"
    )
    
    # Extract sample name - ONLY the GEO name
    sample_name <- sub("_.*", "", basename(files[i]))
    
    # Add counts column to the dataframe
    count_matrix[[sample_name]] <- temp[, ncol(temp)]    
}

```
In addition to the count matrix, I also created a metadata table, in order to map each sample ID to its corresponding treatment condition.

```
# Extracting the names of the files
file_base <- basename(files)

# Extract GEO ID and getting rid of the extra text
geo_id <- sub("_.*", "", file_base)

# Remove GEO ID and underscore
rest <- sub("^[^_]+_", "", file_base)

# Remove suffix
rest <- sub("Aligned.sortedByCoord.out_gene.featureCounts.txt.gz$", "", rest)

# Split by "-"
split_info <- strsplit(rest, "-")

# Extract cell line
cell_line <- sapply(split_info, function(x) {
  # Cell line is the last element before the condition
  # Last element is the condition (BMP1/Cont1/DMSO1)
  x[length(x)-1]
})

# Extract treatment condition
condition <- sapply(split_info, function(x) {
  # Condition is always the last element
  x[length(x)]
})

# Building  metadata table
metadata <- data.frame(
  GEO_ID = geo_id,
  cell_line = cell_line,
  condition = condition,
  file = files,
  stringsAsFactors = FALSE
)

# Strip trailing numbers from condition; We want to group BMP1,BMP2, and BMP3 together.
metadata$condition <- sub("[0-9]+$", "", metadata$condition)


```



