_Time Duration: 27th January, 2026 - 10th February, 2026_

# 8th February, 2026:
## Setting up my R Notebook:

1. To set up the R notebook, I ran the following command in my command line:

```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_assignment1 -v C:\bcb420_assignment1:/home/rstudio/projects risserlin/bcb420-base-image:winter2026
```

2. I then opened the RStudio port http://localhost:8787  and entered my credentials.

3. I then created a new R Notebook, and saved it as A1_TanayaDatar.Rmd.

Since this assignment relied on knitting this notebook as per these instructions:

```
We will be pulling your repos and compiling your notebooks as well. Make sure that all additional packages not in the base docker image are checked for and installed if needed.

Before handing in your assignment test that it will compile with our docker by running the following command:

docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/name_of_rmd.Rmd',output_file='/home/rstudio/projects/name_of_html.html')" > processing_output_filename
```
I need to make sure after each section, I try to compile it, to identify errors initially.
I do so by running this code:

```
docker run --rm -it -v C:\bcb420_assignment1:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image:winter2026 /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A1_TanayaDatar.Rmd',output_file='/home/rstudio/projects/A1_TanayaDatar.html')" > processing_output.txt
```

## Setting up code for Rmarkdown

Based on the lecture guided by the TAs and the example assignments, I created the header, the table of contents, the bibliography section for the R Notebook.  The TAs mentioned having show/hide section for code, and having the table of contents collapsible and scrollable. I used these two [resources](https://stackoverflow.com/questions/67877935/how-to-make-a-table-of-contents-that-can-be-scrolled-manually-in-rmarkdown), to include those [features](https://yihui.org/rmarkdown-cookbook/hook-scroll).

## Introduction + General Overview of Paper

I started by reading the paper, understanding the motive behind the paper. This paper uses 4 cell lines, and looks at 4 different conditions as well. It is important for me to keep in mind, what conditions I want to focus on for differential analysis.

I then wrote the following:
- The Introduction section
- The General Overview Section
- Why I choose this dataset section

# 9th February, 2026:
## Identifier Mapping

- The original mapping had duplicate HGNC symbols.
- I could filter out genes like snoRNAs, or lnRNA's which I am sure will not contribute to the process.
- However, for genes which should not be filtered out, I needed to deal with these duplicates.
- In order to do so, I wanted to write a function which will deal with this and give me the finished matrix.

This was my pipeline:

1. Remove pseudogenes/ snoRNAs
2. Find rows which have duplicates HGNC symbols
3. Store the row data in a temporary variable
4. Remove those duplicated rows entirely
5. Remove the ENSENBL IDS columns
6. Make the HGNC symbols the rownames
7. Now take the temp variable and perform column wise operations to get the average expression
8. Add these new average rows to the data frame.

I knew this was going to be a lengthy process, so I used dplyr to make the function more concise.
I initially created a dummy dataset, and then worked on the function using that. This is a good practice for later projects, so that instead of dealing with real data, I can work on mock data until I know my function works.


## Difference in PCA vs MDS

Although the plots look pretty similar, PCA and MDS do have differences, particularly in their assumptions. I found this website to be a great resource for [that](https://rpubs.com/folwalsh/mdspca).

## Checking Submission

```
PS C:\bcb420_assignment1> docker run --rm -it -v C:/bcb420_assignment1:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image:winter2026 /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A1_TanayaDatar.Rmd',output_file='/home/rstudio/projects/A1_TanayaDatar.html')" > A1_TD_out.txt
```
I ran the following command, and it worked! For some reason I was getting this weird biomart error. So I had to put a timeout on it.

# Good practices:
1. Compiling the notebook after each section was a good practice, as it allowed me to understand where I might be making mistakes, instead of compiling it at the end, and not knowing where the error is.

# Takeaways from Assignment 1

1. You should definitely start the Assignment, atleast planning out what you want to, atleast 3 weeks before.
2.  Making your code and Rmarkdown readable is a skill, which can only be acquired by working on different projects. It is not a skill you can master in a day.
3. The biggest thing I learnt, is that in data analysis, you must be able to infer plots or data, and make conclusions about the dataset.
You can follow the code and generate a MDS plot, but what does it tell me about my dataset? What tweaks should I make?
That is very important.


