* Date: 21st February, 2026
* Estimated Time: 2 hours
* Time Taken: 3 hours

***


## Objective:
To write about the process and rationale for choosing an annotation source for my analysis.

## Annotation Source Choice:
I chose WikiPathways as my annotation resource.

## Rationale:

I tested my top 25 differentially expressed genes from Assignment 1 on various databases, and WikiPathways returned pathways that were most aligned with the experiment of BMP vs control in medulloblastoma cell lines. It returned 8 significant pathways at FDR < 0.05, including "Bone morphogenic protein signaling and regulation" and "ID signaling", both directly relevant to the paper's central finding that LHX2 cooperates with BMP signalling in medulloblastoma. Compared to other databases like KEGG, which returned only 2 hits, WikiPathways provided greater pathway resolution and better coverage of the specific biology being studied, making it more suitable for downstream Cytoscape visualisation. It is also fully open access, regularly updated, and natively supported by g:Profiler, making the analysis reproducible.

***


## [WikiPathways](https://www.wikipathways.org/about.html)

###  1. **What sort of data is it? What sort of information does it offer us?**

WikiPathways is a community resource and database for storing _biological pathway_ annotations.
Each entry is an published article dedicated to a particular pathway, and many types of molecular pathways are covered, including metabolic, signalling, and regulatory pathways. It also hosts different organisms like vertebrates, plants, parasites, fungi, bacteria etc.
It covers _genes, proteins, metabolites, and their interactions within biological pathways._ Any pathway can be edited using the [WikiPathways plugin](https://pathvisio.org/plugins/wikipathways.html) for [PathVisio](https://pathvisio.org/) (1-3).


### **2. When and where was it published? Was it published?**

WikiPathways was founded in 2008 by Thomas Kelder, Alex Pico, Martijn Van Iersel, Kristina Hanspers, Bruce Conklin and Chris Evelo, initially published with this [accompanying paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0006447).
The database has been accompanied by a series of peer-reviewed publications in Nucleic Acids Research, most recently the WikiPathways 2024 paper published in January 2024 (Nucleic Acids Research, Vol. 52, Database issue). The database itself can be accessed and is published here at [wikipathways.org](https://wikipathways.org/)(1).


 ### 3. Is this annotation set updated regularly or is it a static source?

As per the [github](https://github.com/wikipathways) page for this database, it is a regularly updated, dynamic source. Monthly data releases dating back twelve months are available at [data.wikipathways.org](https://data.wikipathways.org/), where users can view new additions of the pathway collection in a variety of data and image formats. New pathways are being added to WikiPathways every month and existing pathways are improved continuously. 


### **4.  Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**

This data can either be accessed via their [main website](https://wikipathways.org/) or using the library [WikiPathways](https://www.bioconductor.org/packages//release/bioc/vignettes/rWikiPathways/inst/doc/Overview.html) or their [github page](https://github.com/wikipathways). Permanent archiving is also available at [Zenodo](https://zenodo.org/communities/wikipathways/records?q=&l=list&p=1&s=10&sort=newest), where collections are assigned persistent identifiers.

### **5. How is the data formatted and released? Does it exist in some sort of standard file format?**

The data is released in various formats. [Zenodo](https://zenodo.org/communities/wikipathways/records?q=&l=list&p=1&s=10&sort=newest) hosts files in ZIP,GMT,PNG,BIN,GPML and GZ formats as seen in the figure below. Additionally, the papers states the database hosts GPML, GMT, SVG, and RDF formats to increase the usability and impact of pathway models (1). In addition to these primary data formats, WikiPathways also supports BioPAX, Reactome, KEGG, as well as directed link-outs, image maps, RSS feeds, and web services (3).

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/726d9f72-d148-4e1e-a4ac-aa6997d384e2" />

_Figure 1. Image depicting different file formats supported by WikiPathways on Zenodo._


### **6. What identifiers are associated with these annotations?**

Each pathway is assigned a WikiPathways ID (WPID) in the format WP#### (e.g., WP554 for the ACE Inhibitor Pathway).
For genes, proteins, and metabolites within pathways, external cross-references (Xrefs) from databases such as Entrez Gene, HGNC, ChEBI, HMDB, InChIKey, and Wikidata are used. References can also be linked to a DOI, ISBN, or PubMed identifier (1).

***


## Feedback:

Professor Ruth mentioned that, although this choice is okay for this homework assignment, I should use a more comprehensive dataset for Assignment 2. 

## References:

1. Agrawal A, Balcı H, Hanspers K, et al. WikiPathways 2024: next generation pathway database. Nucleic Acids Res. 2024;52(D1):D679-D689. doi:10.1093/nar/gkad960
2. https://en.wikipedia.org/wiki/WikiPathways
3. https://www.wikipathways.org/about.html
