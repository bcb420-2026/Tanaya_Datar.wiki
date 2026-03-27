Here I have compiled all the main concepts that I will take from this course.

_Note: These are just a compilation of the major takeways from each assignment/journal/paper. I have included more specific insights on each individual page._

### Assignment 1

1.  The biggest thing I learnt, is that in data analysis, you must be able to infer plots or data, and make conclusions about the dataset. You can follow the code and generate a MDS plot, but what does it tell me about my dataset? What tweaks should I make? That is very important.

2. Making your code and Rmarkdown readable is a skill, which can only be acquired by working on different projects. It is not a skill you can master in a day.


### Assignment 2

1. There is no default way to conduct thresholded analysis with only a certain tool. You can conduct thresholded analysis using DAVID or g:profiler or any other tool. Similarly, for non-thresholded analysis, you can use fgsea, clusterprofiler2 etc.

2. Using the same GMT file, same filtering of GMT file for thresholded and non-threshold analysis, makes comparison of analysis methods and results easier.

3. Before you do analysis, it is important for you to understand the dataset. What is the design you chose, why did you chose that? How does the conditions in the dataset affect the analysis? That can help you perform analysis.

### Assignment 3

1. This assignment taught me how to gain the skills for independent thinking and how to propose and defend my solution.

2. It also taught me how to go about thinking about methods (thresholded vs non-thresholded), and when to use what.

3. I learnt how to concisely represent my results, and how to efficiently communicate the work I have been doing for the past months.

### Journal and Papers

1. Generating pre-normalization plots can help you understand the distribution of data and thresholds for normalization.

2. Post-normalization plots can help verify if normalization was performed correctly.

3. Performing normalization is almost always neccessary to get rid of technical variation.

4. It is good to have experience performing DE in each library. But more importantly, you must know the underlying statistics behind each library to understand when to use which.

5. Visualization of results is very important whether it is a BCV plot, heatmap or volcano plot, specifically the inference/interpretation of these plots can tell you a lot about the dataset and the analysis done on it.

6. Computational reproducibility is critical for reliability, efficiency, and safety in bioinformatics and other fields. Adopting such pratices early on in the analysis, sets you up for progress!

7. A key but often overlooked part of choosing a normalization technique is understanding the statistical assumptions each method relies on.

8. There is no single “best” normalization technique for all RNA‑Seq experiments; instead, researchers should choose methods whose assumptions are most plausible for their specific dataset, and when assumptions are uncertain, consider experimental controls or alternative approaches.

