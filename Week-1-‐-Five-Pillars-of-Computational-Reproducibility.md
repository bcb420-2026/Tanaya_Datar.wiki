_Estimated Time: 1 hour_

_Actual Time: 1.5 hour_


***

# Objective of Paper: 

This paper addresses the challenge of reproducibility in computational research, particularly in bioinformatics. It highlights that although reproducing computational analyses seems straightforward in theory, it is often difficult in practice. The authors propose a practical framework, called the five pillars of reproducible computational research, to ensure that analyses, results, and workflows can be reliably replicated and shared over time.

***

# Key Notes:

* Problem: Bioinformatics studies show very low reproducibility rates (e.g., 5–26% depending on the tool). Irreproducible research can mislead the scientific community, waste resources, and in clinical contexts, endanger patient safety (e.g., Anil Potti chemotherapy case).

* Automated Workflows:
1. Manual methods (spreadsheets, multiple platforms) increase errors.
2. Randomized computations should use fixed seeds to ensure reproducibility.

* Literate Programming:

1. Integrates code with narrative text, producing outputs like tables, charts, and explanations in one document.
2. Tools: R Markdown, Jupyter notebooks, Quarto.

* Code Version Control and Sharing:

1. Distributed version control systems like Git track all changes, facilitate collaboration, manage issues, and prevent code loss.
2. Public repositories (GitHub) improve code discoverability and reuse.

* Compute Environment Control

1. Software updates or differences in system environments can change results.
2. Sharing environment configurations or container images helps others reproduce analyses reliably. **This is why using docker container is beneficial!**

* Persistent Data Sharing

1. FAIR principles: data should be Findable, Accessible, Interoperable, and Reusable.
2. Data must be openly available to ensure reproducibility and facilitate reuse.

* Detailed methods, README files, and metadata link the research paper, code, and data.
* Testing workflows ensures code and results remain reproducible over time.
***

# Main Takeaways:

1. Implementing the five pillars which are automated workflows, literate programming, code version control, environment control, and data/documentation sharing creates workflows that are robust, transparent, and reproducible.

2. A challenge is that journals rarely verify reproducibility during peer review and limited training in data science hinders reproducibility skills.

3. Computational reproducibility is critical for reliability, efficiency, and safety in bioinformatics and other fields.

4. Adopting such pratices early on in the analysis, sets you up for progress!

***
# References:

Mark Ziemann, Pierre Poulain, Anusuiya Bora, The five pillars of computational reproducibility: bioinformatics and beyond, Briefings in Bioinformatics, Volume 24, Issue 6, November 2023, bbad375, https://doi.org/10.1093/bib/bbad375



