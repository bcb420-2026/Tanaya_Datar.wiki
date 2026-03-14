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


<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/ca21bfbf-71a7-4bf7-a58a-690e3c9a2d82" />


***
# GSEA

### **1. Explain the reasons for using each of the above parameters.**

* **Ranked File**:
Using a ranked list allows GSEA to test whether genes from a biological pathway tend to appear toward the top or bottom of the list, rather than relying on an arbitrary significance cutoff (thresholded analysis). This uses all genes, not just significantly different ones, detects coordinated pathway-level changes and avoids loss of information caused by strict p-value thresholds (thresholded analysis).


* **Bader Genesets limit**: This file integrates pathway and functional annotations from multiple databases, including HumanCyc, Panther, Pathbank, Gene Ontology Biological Process, Reactome, and WikiPathways, as well as additional curated pathway collections beyond those available in tools such as g:Profiler, allowing enrichment analysis across a broader set of biological pathways and functional processes. 
The Bader Lab regularly curates and updates these gene sets (monthly), ensuring that the annotations reflect current biological knowledge. Additionally, this dataset removes electronically inferred annotations (IEA) and redundant pathway collections, which helps improve the reliability and interpretability of enrichment results.

* **Max 15 gene set limit**: Pre-filtering removes very small or very large gene sets that are often uninformative and ensures that non-thresholded analysis is performed on only relevant pathways, resulting in more statistically robust enrichment results.
Very small gene sets can produce unstable or misleading enrichment results. Filtering reduces noise from very small pathways and prevents single genes from dominating enrichment scores.


* **Max 200 gene set limit**: Very large gene sets can be too broad and non-specific. Filtering reduces extremely general processes and prevents enrichment signals from being diluted across very large gene lists.

* **Gene set permutation**: In pre-ranked GSEA, the ranking already reflects phenotype differences, so the algorithm cannot permute sample labels. By doing gene-set permutation gene labels are randomly shuffled many times and allows GSEA to determine whether observed enrichment is greater than expected by chance.


### **2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype?**

For each of the genesets answer the below questions:
What is its pvalue, ES, NES and FDR associated with it.
How many genes in its leading edge?
What is the top gene associated with this geneset.



|Index | Sub-type | Top Gene Set | p-value |  ES | NES| FDR| Genes in leading edge | Top gene associated with geneset|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
|  1. | Mesenchymal   | HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION |0.000|0.86|2.60|0.000| ~85 genes (56% of the 152 genes in the gene set) | FBN1|
|  2. | Immunoreactive | HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE |0.000| -0.85| -3.02| 0.000| ~60 genes (72% of the 82 genes in the gene set) |PROCR|



## References
1.  Ruth Isserlin, Bader Lab. CBW Pathways Workshop. Module 2 - GSEA. https://baderlab.github.io/CBW_Pathways_2020/gsea-lab.html

