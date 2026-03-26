_Estimated Time: 30 minutes_

_Actual Time: 50 minutes_


***

# Objective of Paper: 
This paper evaluates how old or outdated gene annotation resources affect the results of pathway enrichment analysis.

***

# Key Notes:

* Pathway enrichment analysis depends on up‑to‑date functional annotations drawn from resources such as GO and Reactome to determine if specific biological processes or pathways are overrepresented in a gene list.

* Although GO and Reactome update their content frequently (GO daily; Reactome quarterly), many tools used for functional analysis rely on databases that have not been refreshed in years

* A survey of literature from 2015 revealed that 67% of ~3,900 studies cited tools using obsolete annotations.

* Over 2009–2016, the number of human biological process terms and molecular pathways nearly doubled, and annotations became richer, more interconnected, and more specific.

* Annotations per gene increased substantially, and a larger fraction of annotations now derive from high‑confidence experimental evidence rather than automated predictions. Fewer genes remain without any functional annotation.

* Some biological insights, such as enrichment of glucose signaling and immune response pathways relevant to tumor biology and treatment, were only detectable with updated annotations.

* To address this, researchers should record annotation update dates, tools should display and maintain historical versions of annotation databases, and updates should be frequent (at least twice per year). As an example of good practice, the authors point to the g:Profiler webserver, which updates quarterly and keeps archived versions.



***

# Main Takeaways:

1. Using outdated gene annotations dramatically reduces the ability of pathway enrichment tools to detect relevant biology, often missing the majority of pathways that would be discovered using current databases.
2. Bioinformatics tools, researchers, and reviewers must prioritize annotation updates and transparency about database versions to ensure valid, reproducible, and biologically meaningful results.


***
# References:
Wadi, L., Meyer, M., Weiser, J. et al. Impact of outdated gene annotations on pathway enrichment analysis. Nat Methods 13, 705–706 (2016). https://doi.org/10.1038/nmeth.3963