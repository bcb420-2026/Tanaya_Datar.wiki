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

9th February, 2026:
## Data Processing and Filtering of genes

-





## Good practices:
1. Compiling the notebook after each section was a good practice, as it allowed me to understand where I might be making mistakes, instead of compiling it at the end, and not knowing where the error is.

