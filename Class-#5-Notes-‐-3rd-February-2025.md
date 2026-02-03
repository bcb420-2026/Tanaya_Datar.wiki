## Topics we covered:
## Normalization

1. Need to normalize data
2. Technological Variation
3. Biological Variation
4. Normalization by library size
5. Normalization Methods - normal distribution, bimodal distribution, poisson distribution, power log distribution.
6. TMM, RLE

## Differential Expression
1.
2.


## Heatmaps



## Homework:
- Add notes about the papers linked on Quercus to your Journal.
- Render the normalization notebook
- Render the differential expression notebook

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

9. 


