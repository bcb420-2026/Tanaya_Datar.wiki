* Date: 14th March, 2026
* Estimated Time: 2 hours
* Time Taken: 2 hours

***

# Objective:
To understand how to perform non-thresholded analysis using GSEA with a ranked list of genes.

***
# Task:
Using the ranked list of genes as our query set, we will use GSEA to perform enrichment analysis with the following parameters:

* [Mesenchymal vs Immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)

* Genesets from the [baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from September 1, 2025 containing GO biological process, no IEA and pathways.

* maximum geneset size of 200

* minimum geneset size of 15

* gene set permutation

# Running GSEA

I ran GSEA using the desktop application with the following options, following this [tutorial:](https://baderlab.github.io/CBW_Pathways_2020/gsea-lab.html)


<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/ca21bfbf-71a7-4bf7-a58a-690e3c9a2d82" />


***
# GSEA

***

### **1. Explain the reasons for using each of the above parameters.**

* Ranked File:

* Bader Genesets limit:

* Max 200 gene set limit:

* Max 15 gene set limit:

* Gene set permutation:

### **2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype?**

For each of the genesets answer the below questions:
What is its pvalue, ES, NES and FDR associated with it.
How many genes in its leading edge?
What is the top gene associated with this geneset.



|Index | Sub-type | Top Gene Set | p-value |  ES | NES| FDR| Genes in leading edge | Top gene associated with geneset|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
|  1. | Mesenchymal   | 
|  2. | Immunoreactive | 




## References

