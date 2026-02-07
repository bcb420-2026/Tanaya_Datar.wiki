## After class questions: 3rd February, 2026
I had some questions regarding my dataset, and asked the professor some questions after class:

### Q. 1 If my paper does not mention any outliers in the dataset? What do I mention for this question? "Were there any outliers in your dataset? How were they handled in the originating paper? How many outliers were removed?"

### Answer: 

Take your data and make an MDS plot. In MDS plot we should see clear separation of clusters. If there is not a clear separation, think did I go wrong in labelling samples or maybe this sample is weird? Explain what could possibly be the issue.


### Q. 2. My dataset has 4 cell lines (CHLA01, CHLA01R, D425, MB002). For Assignment 1, should I: Analyze just one cell line (simplest)? or Do multiple separate analyses?

### Answer:

It is up to you. Look at MDS plot - you do not need to use them all; clearly separates -> make your own decision


### Q.3. The paper used DESeq2 normalization. Should I use the same method to validate against their results, or is it okay to use TMM/edgeR or other methods?


### Answer: 

You can use any normalization method that you like. edgeR is easier to handle.



### Q. 4. After filtering for low counts and removing duplicates, I expect ~15,000-18,000 unique genes for DE analysis. Is this sufficient coverage?

### Answer:

Yes, that is sufficient coverage.

### Q.5. My dataset already has HUGO gene symbols for each ENSEMBL id. What do I do about that?

### Answer:

Do my own mapping and check if identifiers are different; redo it; mention if which mapping is better; because it is based on ENSEMBL when they did the experiment; ENSEMBL ids could have been retired/ changed and lose those values;/ no longer have records, new ENSEMBL ids -> you can use the original for those.


### Q.6 How to handle 6,657 duplicate symbols?

### Answer: 

After you filter lowly expressed genes, they should be removed.


## Office Hours: 4th February 2026

Notes:

1. You need to make both volcano and heatmaps for differential analysis.
2. You need to mention only one line in the notebook, as to how you compiled that data. The extra information you can include in the Journal.
3. Make sure you follow the notes that the TAs mentioned in class.
4. Make sure you note the coverage of the dataset before vs after QC and at the end.
5. When designing the question for differential analysis, try out different parameters which you think will produce clean clustering. If it is not clean, explain the rationale.



# KEY TAKEAWAY:

This assignment focuses more on the correct justification for the choice you made, rather than right or wrong. Explain and justify each decision you made. Even if the dataset turns out to be bad, explain that this dataset is bad and what is the reason for it.


