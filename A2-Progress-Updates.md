# 2/3/2026

1. Created a docker container for Assignment 2 from the bcb420 docker image.
2. I included the subsections from Assignment 1, and created a basic outline for the assignment (Headers, References).

# 3/3/2026

1. I started off by going through all the material from the past two weeks of lecture.
2. I also went through the notebooks, and tried to understand the material.
3. The professor recommends we use the GMT file for thresholded and non thresholded analysis, gprofiler can be used with a GMT file.
4. For G:Profiler I chose to keep significant = TRUE.

- What does the significant = TRUE mean?
Significant = TRUE means that you only want g:profiler to return the geneses that are significant (defined by g:profiler as anything with corrected p-value < 0.05).  It just means that g:profiler returns less results.  If you set it to false then g:profiler will return all sets that had an overlap with your query irrespective of significance

- When I ran g:profiler with significant = FALSE, I got these statistics:
1. Smallest p value = 8.288728e-06
2. 2571 results were returned
3. Top pathway = REGULATION OF NEURON DIFFERENTIATION%GOBP%GO:00 and REGULATION OF OSTEOBLAST DIFFERENTIATION%GOBP%GO:0045667; consistent with results.

- - When I ran g:profiler with significant = TRUE, I got these statistics:
1. Smallest p value = 4.279272e-06
2. 88 results were returned
3. Top pathway = REGULATION OF OSTEOBLAST DIFFERENTIATION%GOBP%, REGULATION OF NEURON DIFFERENTIATION%GOBP%GO:004; consistent with results

Setting significant = TRUE filters out ~97% of your pathways, keeping only those with p < 0.05. The 88 results are much more statistically robust.

# 5/3/2026

1. The most recent GMT file March_02_2026 seemed to be causing issues, due to duplicate gene set names. I figured this out when I ran GSEA UI with that file, and got this error.

```

<Error Details>

---- Full Error Message ----
There were errors: ERROR(S) #:1
Parsing trouble
java.lang.RuntimeException: There were errors: ERROR(S) #:6102 ...

---- Stack Trace ----
# of exceptions: 1
------There were errors: ERROR(S) #:6102
GeneSets should have unique names. The lookup is case INsensitive. Found duplicate name: Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_02_2026_symbol.gmt#RAC1 PAK1 P38 MMP2 PATHWAY%WIKIPATHWAYS_20260211%WP3303%HOMO SAPIENS
GeneSets should have unique names. The lookup is case INsensitive. Found duplicate name: Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_02_2026_symbol.gmt#IMATINIB AND CHRONIC MYELOID LEUKEMIA%WIKIPATHWAYS_20260211%WP3640%HOMO SAPIENS
GeneSets should have unique names. The lookup is case INsensitive. Found duplicate name: Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_02_2026_symbol.gmt#CLEAR CELL RENAL CELL CARCINOMA PATHWAYS%WIKIPATHWAYS_20260211%WP4018%HOMO SAPIENS

	at org.gsea_msigdb.gsea/edu.mit.broad.genome.Errors.barfIfNotEmptyRuntime(Errors.java:77)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.Errors.barfIfNotEmptyRuntime(Errors.java:63)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.objects.AbstractGeneSetMatrix.initMatrix(AbstractGeneSetMatrix.java:56)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.objects.DefaultGeneSetMatrix.<init>(DefaultGeneSetMatrix.java:38)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.GmtParser.parse(GmtParser.java:122)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.readGeneSetMatrixT(ParserFactory.java:716)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.read(ParserFactory.java:774)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.read(ParserFactory.java:736)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserWorker.doInBackground(ParserWorker.java:53)
	at java.desktop/javax.swing.SwingWorker$1.call(Unknown Source)
	at java.base/java.util.concurrent.FutureTask.run(Unknown Source)
	at java.desktop/javax.swing.SwingWorker.run(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(Unknown Source)
	at java.base/java.lang.Thread.run(Unknown Source)
```
Hence for all analysis, I used the September_02_2025 version of the GMT file.

2. All GMT files from the Bader Lab are very large and contain datasets of varying ranges, some very small and some very large. In order to make proper hypothesis about whether certain gene sets are enriched, it is important to filter such genesets to avoid getting false pathways. To maintain consistency between thresholded and non-thresholded analysis, we set a limit of genesets to be between 15- 100 for both analysis. This means we can compare thresholded and non-thresholded ignorning differences in pathways, and actually see the difference in analysis.


# 6/3/2026
1.  When I conducted GSEA analysis, with the gene set limits between 15 and 200, and with 1000 permutations, I got and error that said there were too many permutations to compute, and that GSEA could not handle this. This is possibly because we had too many genes in the ranked list, and we were performing 1000 permutations with the GMT file with too many pathways.

```
if(run_gsea){
  command <- paste("",gsea_jar,  
                   "GSEAPreRanked -gmx", dest_gmt_file, 
                   "-rnk" ,file.path(working_dir,rnk_file), 
                   "-collapse false -nperm 1000 -scoring_scheme weighted", 
                   "-rpt_label ",analysis_name,
                   "  -plot_top_x 20 -rnd_seed 12345  -set_max 200",  
                   " -set_min 15 -zip_report false ",
                   " -out" ,output_dir, 
                   " > gsea_output.txt",sep=" ")
  system(command)
}

```
In order to deal with this, I changed the limits of the genesets to 15-100. This allowed for GSEA to be conducted. I maintained the same limits for thresholded analysis for an apples to apples comparison.


# 7/3/2026
1. I tried the tutorials on how to use Cytoscape and then tried to create an Enrichment Map.
2. How to download Apps on Cytoscape:
- Go to AppStore in Apps section of Cytoscape-> Search for the term "AutoAnnotate".
- Download the file
- Go to to AppStore in Apps section of Cytoscape -> Download from file

3. Interestingly, when I created my Cytoscape map, I saw that there were no blue nodes at all. I viewed the FDR-q values and saw that all gene pathways in my na_neg had FDR values less than 0.05. When I increase the FDR value, the blue nodes appeared. This was unusual, but also the paper uses NES as a measure instead of FDR q-values for their map.

4.  I also was confused about thresholded analysis. Do we consider significant to be TRUE or FALSE, since we are making our enrichment map only from GSEA results? significant means we are not considering the inbuilt threshold for g:profiler.

# 8/3/2026
1. I finish generating the code for all parts of the assignment
2. I will now intepret these graphs, and write how other papers support these results.
3. Since BMP7 is an enhancer of oncogenic medulloblastoma programs, including stemness, tumor propagation, and chemoresistance, we can justify why we see only enriched programs.


## Takeaways from Assignment2

1. There is no default way to conduct thresholded analysis with only a certain tool. You can conduct thresholded analysis using DAVID or g:profiler or any other tool. Similarly, for non-thresholded analysis, you can use fgsea, clusterprofiler2 etc.

2. Using the same GMT file, same filtering of GMT file for thresholded and non-threshold analysis, makes comparison of analysis methods and results easier.

3. Before you do analysis, it is important for you to understand the dataset. What is the design you chose, why did you chose that? How does the conditions in the dataset affect the analysis? That can help you perform analysis.


