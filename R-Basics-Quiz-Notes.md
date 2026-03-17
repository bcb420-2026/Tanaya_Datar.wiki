**Name:** _Tanaya Datar_

**Date:** _January 5, 2026 - January 20, 2026_

**Estimated Time:** _10 hours_

**Time Taken:** _14 hours_

# Basic R Syntax

* Vectors are mutable, rest of the empty spots are filled with NA:
```
x <- c(1:3)
x[4]<- 4
x[7]<- 7
```

* Recycling of values, if vector lengths are uneven

```
x<- c(1:20)
x[c(TRUE, FALSE)] # Evaluates like x[c(TRUE, FALSE,TRUE, FALSE,TRUE, FALSE,TRUE, FALSE...)]

```
* Adding a number to a vector, adds that number to all values in the vector

```
myVec <- c(1,2,3)
myVec <- myVec + 1
myVec
> 2 3 4
```

# Data Frames

* Remove a row or column from the dataframe

```
# Remove row
df <- df[-1,]
# Remove column
df <- df[,- 2]
```

* When creating a dataframe, it is important to do `stringasFactors` = FALSE.

* If the number of rows is not the same as number of columns, and the dataframe does not have enough values to fill in, then it will recycle values.

* Add a new row or column

```
# Add a row
df <- rbind(df, data.frame(name = "Charlie"))
# Add a column
df <- cbind(df, data.frame(name = "Lola"))

```
# Lists

* Create lists via lists()
* Access lists via [[]]
* Assign values by `x[[1]] <- "TRUE"`
* `lapply` applies the function to each element of the list
* Subsetting difference

```
x[c(3,1)] -> extract 3rd and 1st element only
x[c(3:1)] -> extract 3rd, 2nd and 1st element

```
* order() function returns indices of ordered vector (increasing)

```
v <- c(10,30,5)
order(v)
3 1 2
```
* grep, which -> return indices
* >, ==, < -> return logical vectors

# Abstractions

* Abstractions focus on how to make representations easy/ reduce complex representations to simpler form
* Examples of abstractions:
- Amino Acid sequence
- Nucleotide sequence
- 3D structure
* Polymer - 20 letter AA code
* Conformation - XYZ axes/ matrices
* Interaction - Node/ edge relationship; you can add attributes to edges
* Function - Ontology, DAG
* Taxonomy - Hierarchy
* Evolutionary Relationship - Tree

# Storing Data in R

* These are equivalent, and will return the same thing 
`proteins[,"NAME"] == proteins$NAME`

* File quick commands

```
> save (proteins, file = "proteins.csv")
> load ("proteins.csv")
> rm("proteins.csv")
```

* R is accessible for all users via Rscripts or consoles/ using RStudio
* Query of R: Subset Dataframe, JSON
* Storage of R: Single user, manually edits

* Primary vs Secondary Database: Raw data originated from experiments vs Data that is inferred/ interpreted
* How to query GENBANK

```
> flagellin AND plant OR (receptor or LRR) Yixen Li[AU] NOT "Arabidopsis"[ORGN] AND refseq[FILTER]

> FLS2[GENE]
```

# Practice Quiz Notes:

* grep always returns a vector
* grep needs a pattern in "" which it will try to find
* [^0-9] vs ^[0-9]; not 0-9 vs starts with 0-9
* which () <- returns indices that match the condition inside
* Although in Python it is len(), here it is length()
* gsub() <- searches for a position in a string and replaces it with a pattern

```
text < - "I love dogs"
gsub("love", "like", text)
text
> "I like dogs"


text <- "I love apples. Apples are tasty"
gsub("apples", "oranges", text, ignore.case = TRUE)
text
> "I love oranges. oranges are tasty"

```
* sub() vs gsub(): sub() only replaces the first instance of that string/pattern
* If 2 vectors have the same length, then operations like +,-, / are all element wise operations
