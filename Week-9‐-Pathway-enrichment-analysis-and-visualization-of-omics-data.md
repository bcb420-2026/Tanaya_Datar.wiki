_Estimated Time: 1 hour_

_Actual Time: 1.5 hour_


***

# Objective of Paper: 
To provide a practical guide for performing pathway enrichment analysis on omics data, enabling researchers to identify biologically meaningful pathways from large gene lists using tools such as g:Profiler, GSEA, Cytoscape, and EnrichmentMap.

***

# Key Notes:

* Pathway enrichment analysis is used to interpret large gene lists from omics data (e.g., RNA-seq).It identifies biological pathways that are statistically over-represented.
* Pathway enrichment analysis: A statistical method to determine whether specific pathways appear more often in a gene list than expected by chance.
* Thresholded Analysis Input: Gene List: A filtered set
* Non-thresholded Analysis Input: Ranked gene list: Genes ordered by score

Step 1: Define gene list

Requires preprocessing:
1. Normalization
2. Statistical testing

Output includes:
1. P values
2. Adjusted P values (FDR)
3. Fold change


Step 2: Perform enrichment analysis
Thresholded via gprofiler or non-thresholded analysis via GSEA.

Step 3: Visualization
Many pathways overlap hence we need simplification.
Tools like Cytoscape + EnrichmentMap:
Show pathways as networks,
Group similar pathways into themes

* Multiple Hypothesis Correction:
Needed because many pathways are tested, via FDR or Bonferroni

* Types of statistical tests
1. Ranked vs non-ranked
2. Exact vs permutation-based
3. Competitive vs self-contained

* Limitations: 
1. Misses pathways controlled by few genes
2. Depends on pathway database quality
3. Bias toward well-studied pathways
4. Ignores unannotated genes (“dark matter”)
5. Assumes independence between genes/pathways (not always true)

***

# Main Takeaways:

1. Essential tool for making sense of large omics datasets
2. Works best when there are many genes in a pathway show signal
3. Combines statistics + biology for interpretation
4. Visualization is critical for understanding results


***
# References:

Reimand J, Isserlin R, Voisin V, et al. Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nat Protoc. 2019;14(2):482-517. doi:10.1038/s41596-018-0103-9