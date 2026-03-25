_Estimated Time: 1 hour_

_Actual Time: 1 hour_


***

# Objective of Paper: 
This paper aims to explain how RNA sequencing data should be analyzed, especially for beginners in molecular biology. It focuses on helping researchers understand not just which tools to use, but why they are used, by presenting a decision-based framework.

***

# Key Notes:

* RNA-Seq is a sequencing method that measures gene expression across the entire transcriptome by converting RNA into cDNA and sequencing millions of fragments.

* Preprocessing steps: Quality Control (QC), Trimming, Alignment,  Post-alignment QC, Quanitification.

* Experimental Design: Reliable results require multiple biological replicates (at least ~3 per group). Keep this in mind while choosing paper for analysis.

* Normalization: Raw read counts are biased by sequencing depth and gene length, so they must be adjusted.
* Methods for Normalization: CPM, TMM, TPM, RPKM.

* Data Scaling: 
1. Log transformation: simple but unstable for very low counts
2. Z-score: highlights relative differences but removes absolute expression levels

* Data Validation: PCA (Principal Component Analysis) is commonly used to visualize sample similarity.

* DEG: Identifies genes that are expressed differently between conditions. Standard statistical tests don’t work well because RNA-Seq data has uneven variance.

***

# Main Takeaways:

1. RNA-Seq analysis requires understanding statistical assumptions and methodological choices to produce reliable results.
2. Each step (preprocessing, normalization, scaling, and analysis) introduces potential biases, so careful decision-making is essential throughout the workflow.



***
# References:
Dawadi P, Pokharel B, Shrestha A, Niraula D, Naeem A, Miura S, Roy M and Nepal S (2025) From bench to bytes: a practical guide to RNA sequencing data analysis. Front. Genet. 16:1697922. doi: 10.3389/fgene.2025.1697922