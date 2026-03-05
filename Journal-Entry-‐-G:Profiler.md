* Date: 5th March, 2026
* Estimated Time: 1 hours
* Time Taken: 3 hours

***

# Objective:
To understand how to perform network and pathway enrichment analysis using G:Profiler using a list of genes.

***
# Task:
Using the list of genes as our query set, we will use [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) to perform enrichment analysis with the Reactome, GO: Biologoical Process, and Wiki Pathways datasets using Benjamini Hochberg FDR correction method.

<img width="860" height="450" alt="image" src="https://github.com/user-attachments/assets/5533c72f-c702-4436-921a-db2d6165b399" />


***
# [G:Profiler](https://biit.cs.ut.ee/gprofiler/gost)

***

### **1. What is the top term returned in each data source?**


|ID| Source |Term ID |Term Name |padj (query_1)|
|----------|----------|----------|----------|----------|
|  1. | GO:BP   | GO:0002376   |  immune system process | 6.417×10-149  |
|  2. | Reactome   | REAC:R-HSA-1682  | Immune System|  1.926×10-75 |
| 3.  | WikiPathways   | WP:WP3945 | TYROBP causal network in microglia  | 1.259×10-21  |

### **2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

The number of genes in each genesets can be reported by looking at the T, U and Q section of the results.

|ID| Source |GeneSet |Number of genes in geneset |
|----------|----------|----------|----------|
|  1. | GO:BP   | immune system process | 2871| 
|  2. | Reactome   | Immune System|  2085| 
| 3.  | WikiPathways   |TYROBP causal network in microglia  | 60  |



### **3. How many genes from our query are found in the above genesets?**

|ID| Source |GeneSet |Number of genes in geneset | Number of Genes from our query found in the genesets|
|----------|----------|----------|----------|----------|
|  1. | GO:BP   | immune system process | 2871|  291|
|  2. | Reactome   | Immune System|  2085| 217|
| 3.  | WikiPathways   |TYROBP causal network in microglia  | 60  |27 |


### **4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

We can do this by moving the slide bar above our results section. We do observe a change in results from what we saw previously in 2 databases, while WikiPathways top result stays the same. The new results are:

|ID| Source |Term ID |Term Name |padj (query_1)|
|----------|----------|----------|----------|----------|
|  1. | GO:BP   | GO:0019882|  antigen processing and presentation | 1.087×10-39 |
|  2. | Reactome   | REAC:R-HSA-1989|  Immunoregulatory interactions between a Lymphoid and non-Lymphoid Cell|  1.046×10-27 |
| 3.  | WikiPathways   | WP:WP3945 | TYROBP causal network in microglia | 1.259×10-21  |


The number of genes that overlap in our query and the geneset have also reduced to around 40. We can also see the pathways/ gene sets have become more specific than a broader "immune system" result we got previously.


### **5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

As per the Zhang et al. paper (2), there are four different ovarian cancer subtypes:

1. Immunoreactive: Characterized by High immune activity and has T cell signaling, antigen binding, immune response as enriched pathways.
2. Differentiated: Characterized by Cell maturation, development  and has differentiation, morphogenesis as enriched pathways.
3. Proliferative: Characterized by High growth/replication and has as Cell cycle, DNA replication, mitosis enriched pathways.
4. Mesenchymal: Characterized by EMT, migration and has Extracellular matrix, migration as enriched pathways.

By observing our results from Question 1 and Question 4, particularly as all the terms were immune related, the gene list represents the Immunoreactive subtype.


### **6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

I looked at the TFEC column across all genesets retuned, but saw that it was not annotated in any of the pathways. This was surprising. But this could be because we have limited genesets to be between 5 and 200. Let include all genesets and try to find TFEC again.

We observe that TFEC is found in 4+ GO:BP pathways.

The terms associated with it, were:
1.  response to stimulus

2. positive regulation of biological process

3. immune response-regulating cell surface receptor signaling

4. cellular response to stimulus


**_Inference:_**

Each of the genesets have more than 3000+ genes indicating that these are broad pathways.
TFEC is involved in broad immune/regulatory processes, not in specific narrow pathways


## References

1. Reimand J, Kull M, Peterson H, Hansen J, Vilo J. g:Profiler--a web-based toolset for functional profiling of gene lists from large-scale experiments. Nucleic Acids Res. 2007 Jul;35(Web Server issue):W193-200. doi: 10.1093/nar/gkm226. Epub 2007 May 3. PMID: 17478515; PMCID: PMC1933153.

2. Zhang, S., Jing, Y., Zhang, M. et al. Stroma-associated master regulators of molecular subtypes predict patient prognosis in ovarian cancer. Sci Rep 5, 16066 (2015). https://doi.org/10.1038/srep16066