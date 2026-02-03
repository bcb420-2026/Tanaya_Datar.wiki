## Topics we covered:
## Normalization

1. Need to normalize data
2. Technological Variation
3. Biological Variation
4. Normalization by library size
5. Normalization Methods - normal distribution, bimodal distribution, poisson distribution, power log distribution.
6. TMM, RLE

## Differential Expression
1. How to perform differential expression
2. Filtering lowly expressed genes
3. Scoring your data - Limma, edgeR, DeSeq2, 
4. Corrections
5. Plotting BCV
6. Creating Volcano Plots

## Heatmaps
1. 
2. 


## Homework:
- Add notes about the papers linked on Quercus to your Journal.
- Render the normalization notebook
- Render the differential expression notebook
- The notebooks have a clean vs bad dataset; plots are raw - WE DO NOT WANT THESE FOR ASSIGNMENTS

## Notes:

# Normalization:

1. Why normalize data? 

* It is the first step in analysis
* Sequencing environment always varied, batch effects occur, and we want to take those into account.

2. Technical Variation we want to eliminate, whereas Biological Variation is what we want to keep.

3. When you perform analysis, you want the environment to be the same to maintain consistency, which can be obtained by using Docker.

4. We normalize by library size -> done in edgeR and Deseq2 just count the counts; this is because of different sequencing depths.

5. RPKM: We no longer use. Why? If a gene is longer than another, does not effect capture ; every gene had equal probability of being captured

6. DESEQ2 and edgeR use raw counts

7. Sequencing data models Possion distribution -> lots of 0's and 1's.

8. Z- score: helps us see differences in between genes.

9. RNA-seq better follow negative binomial; which is a form of poisson distribution; because low expressed genes exist and are all over the place.

10. TMM: ignore high and low values; similar to quantile; ignore extreme values.

11. DESEQ2 utilizes RLE.

12. Deseq2 vs edgeR -> edgeR more control over object; 

13. What is a MA plot?
An MA plot is a scatter plot used to visualize the differences between two samples, commonly in genomic data like RNA-seq or microarray analysis. It displays the log-intensity ratio (M=Minus, representing Fold Change) on the y-axis against the average log-intensity (A=Average, representing mean expression) on the x-axis, allowing for quick identification of differentially expressed gene

14. After normalization -> plot before and after. You should see it is vertically shorter. Shrinks vertically.

# Differential Expression:

1. TPM/RPKM/FPKM normalized based on length, and it is hard to go back to raw counts.
2. Limma - E- Baysian method
3. $tumour type -> before you calculate normalization factor look at these types or look at design matrices; you need to tell all variables associated with your model.
4. More information about libraries in these notebooks.
5. MDS plot -> plot first two PC's of data.
6.  Look at the code used to plot the MDS
7. Perform multiple hypothesis testing. "adjust.method = "
8. P value correction; 
9. EdgeR -> specifically used for RNA-seq data; negative binomial distribution
10. QuasiLikelihood -> mostly used, but sometimes you do not have enough data to fit design so use the first one.
11. How to estimate dispersion -> measure 
12. Figure -> low counts -> more variability, high counts -> less variability.
13. When you do DE, state what factor like $tumour -> individual coefficient; here you want to see between primary vs recurrent!
14. Then filter with p values and FDR, and find genes with correction.
15. Good way to visualize this data - USE A HEATMAP for differential expression
16. Heatmap -> needs to scale matrix -> scale across genes to highlight samples that are the most different.
17. If you do not scale it, you get white and red, if u scale it you will see up and down regulation with blue, red and white.
18. Heatmap is noisy; we should get a clear red and blue; fix this by: 
* switching off clustering- clustering is by pearson method; but sm algo cannot find the clusters properly 

* add factors like brca genotype and add top_annotation; which associates colours with the three variables.

* graph volcano plot; change from FDR to p value, which improves signal.




