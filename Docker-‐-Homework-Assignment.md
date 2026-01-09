# Task 3: Docker Homework Assignment

## STEPS Completed:

## 1. Create your own Docker File

_**Time Taken: 5 minutes**_

Steps Taken to Complete:

1. I first created a [DockerFile](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/), in my local directory on Windows, with the following text to include the libraries:

```
# Start from the course base image
FROM risserlin/bcb420-base-image:winter2026

# Install CRAN package
RUN R -e "install.packages('pheatmap', repos='https://cloud.r-project.org/')"

# Install Bioconductor packages
RUN R -e "if (!requireNamespace('BiocManager', quietly = TRUE)) install.packages('BiocManager'); BiocManager::install('DESeq2')"
RUN R -e "if (!requireNamespace('BiocManager', quietly = TRUE)) install.packages('BiocManager'); BiocManager::install('enrichplot')"

# Set working directory inside container
WORKDIR /home/rstudio/projects
```

## 2. Creating my own Docker Image

_**Time Taken: 5 minutes**_

Steps Taken to Complete:

1.  I used the build command to generate the image as indicated below and named it tanayadatar -> remember to keep it lowercase.

<img width="1912" height="585" alt="image" src="https://github.com/user-attachments/assets/019c93a9-a028-4383-a94d-98ba57d2bcb2" />

## 3. Create a container with your Docker image

_**Time Taken: 2 minutes**_

Steps Taken to Complete:

1. I followed the same steps as I did in Journal Entry 2 Docker and as indicated in the image below:

<img width="1853" height="492" alt="image" src="https://github.com/user-attachments/assets/03008251-4bfd-424d-8c50-0b39ed95c9c0" />

## 4. Use your image to create a basic RNotebook 

_**Time Taken: 5 minutes**_

Steps Taken to Complete:
1. I followed the same steps as I did in Journal Entry 2 Docker by logging into http://localhost:8787 and using my username and password. This opened up RStudio.

<img width="975" height="476" alt="image" src="https://github.com/user-attachments/assets/b1cbd55e-5007-40ee-a023-fc578c3bb644" />

2. I created a new Rmarkdown notebook called HW1. I placed this in the projects section.

Then I wrote code to follow these steps:

* Create a 5 by 10 matrix of random integers

* Define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5

* Define row names as gene1, gene2, gene3 ...

* Compute the fold change for each gene.

```
# Setting seed for reproducibility.
set.seed(123)

# 1. Creating a 5 x 10 matrix of random integers
mat <- matrix(sample(1:100, 50, replace = TRUE), nrow = 5, ncol = 10)

# 2. Defining column names
colnames(mat) <- c("cond1","cond2","cond3","cond4","cond5",
                   "ctrl1","ctrl2","ctrl3","ctrl4","ctrl5")

# 3. Defining row names
rownames(mat) <- paste0("gene", 1:5)

# 4. Computing fold change of each gene
fold_change <- rowMeans(mat[,1:5]) / rowMeans(mat[,6:10])

# 5. Viewing the Results
mat
fold_change

```

6. When I ran the code, I got the following results:
<img width="880" height="309" alt="image" src="https://github.com/user-attachments/assets/87ea99fc-6106-400f-b500-5681fb3785e7" />


## 5. Push your Docker file and your basic RNotebook to your github repo

_**Time Taken: 5 minutes**_

Steps Taken to Complete:

1. I ran this code in the terminal:

```
git init
git add .\HW1.Rmd
git add .\Dockerfile
git status
git commit -m "Add Dockerfile and basic RNotebook"
git branch -M main
git pull origin main

```

2. I then checked my repository on GitHub to make sure the required files are present.

## Errors:
1. When choosing a local directory in Windows, navigating through many directories is difficult. Try to choose a directory that is in Users. Else you will have to navigate it through such a command which is time consuming to type each time:
cd '.\OneDrive - University of Toronto\4Y\4W\BCB420\HW1'


2. This error means the 8787 port is occupied. 
<img width="1915" height="154" alt="image" src="https://github.com/user-attachments/assets/cc8ad33e-7cd9-4ab7-9bf2-f2e7a10cda26" />


To solve this follow the steps:


<img width="1916" height="767" alt="image" src="https://github.com/user-attachments/assets/7b83fe1e-9ebd-41f5-9ad8-c23998222753" />

Essentially, you need to remove the existing instance of the port to run your instance.

3. Always pull first, before pushing or else you will get an error like below:
<img width="1766" height="851" alt="image" src="https://github.com/user-attachments/assets/cafd984b-75d7-4878-8686-b7985d2e7b33" />

## New Learnings:
1. How to add libraries to an image.
2. How to use your image to create a basic RNotebook 

## Final Thoughts:
1. Docker seems a harder than I thought. Virtual conda environments are great, but have to familiarize myself a bit more with Docker.




