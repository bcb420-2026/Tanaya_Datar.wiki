## Overall Time Taken: 1.5 hrs

## STEPS Completed:

## 1. Setting up the book
_**Time Taken: 30 minutes**_

1. I went to the location of my cloned repo:

```
cd '.\OneDrive - University of Toronto\4Y\4W\BCB420\REPO'
```
2. I added the repo to mine by the following code and then checked if that was successful:

```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2> git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git

PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2> git remote -v
external        https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git (fetch)
external        https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git (push)
origin  https://github.com/bcb420-2026/Tanaya_Datar.git (fetch)
origin  https://github.com/bcb420-2026/Tanaya_Datar.git (push)

```

3. I then added the repository as a subtree by the following code:

```
PS C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO> git subtree add --prefix=HW2/in_class_exercises/using_geometadb external main --squash
git fetch external main
remote: Enumerating objects: 79, done.
remote: Counting objects: 100% (79/79), done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 79 (delta 23), reused 66 (delta 15), pack-reused 0 (from 0)
Unpacking objects: 100% (79/79), 387.07 KiB | 815.00 KiB/s, done.
From https://github.com/bcb420-2026/Exercise_Finding_Expression_data
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> external/main
Added dir 'HW2/in_class_exercises/using_geometadb'
```
4. I then opened this book via docker in terminal using the following steps, followed by logging into RStudio with the credentials:

```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:/Users/Tanaya/OneDrive - University of Toronto/4Y/4W/BCB420/REPO/HW2:/home/rstudio" risserlin/bcb420-base-image:winter2026
```

5. To check if my location was correct I ran the following code in RStudio: 

```
> getwd()
[1] "/home/rstudio"
> setwd("/home/rstudio/in_class_exercises/using_geometadb")
> getwd()
[1] "/home/rstudio/in_class_exercises/using_geometadb"
> 

```

7. Then I rendered the book, which took around 15 minutes for it to be completely rendered.

```
bookdown::render_book(".")
Rendering book in directory '.'


processing file: geometadb-tutorial.Rmd

```
## Errors:

1. When I used this to open a docker container:
```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v C:\bcb420_quiz:/home/rstudio/projects risserlin/bcb420-base-image:winter2026

```
and in RStudio I did this:
```
setwd("HW2/in_class_exercises/using_geometadb")
```

However, 
My docker code has 
C:\bcb420_quiz:/home/rstudio/projects

You mounted your local folder C:\bcb420_quiz into the container as /home/rstudio/projects
That means, inside Docker, your repo lives at /home/rstudio/projects

I want to access HW2. My HW2 is not at /home/rstudio/projects, but I want it to be there: /home/rstudio/projects/HW2/in_class_exercises/using_geometadb

Instead I run:
```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2":/home/rstudio risserlin/bcb420-base-image:winter2026
```


2. When I ran the code above I got an error:
```
PS C:\Users\Tanaya> docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2":/home/rstudio risserlin/bcb420-base-image:winter2026
docker: invalid reference format

Run 'docker run --help' for more information
PS C:\Users\Tanaya> docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2:/home/rstudio risserlin/bcb420-base-image:winter2026
docker: invalid reference format

Run 'docker run --help' for more information
PS C:\Users\Tanaya> docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v 'C:\Users\Tanaya\OneDrive - University of Toronto\4Y\4W\BCB420\REPO\HW2':/home/rstudio risserlin/bcb420-base-image:winter2026
docker: invalid reference format

Run 'docker run --help' for more information
PS C:\Users\Tanaya>

```
As terminal does not like backslashes and single '', we run this which works, note the "-v":

```
docker run -d -p 8787:8787 -e PASSWORD=quiz123 --name bcb420_quiz -v "C:/Users/Tanaya/OneDrive - University of Toronto/4Y/4W/BCB420/REPO/HW2:/home/rstudio" risserlin/bcb420-base-image:winter2026
````



## New Learnings:
1. How to add a subtree to your repository, and render a book in R studio.


## Final Thoughts:
1. You should have an estimate of how long something will take based on file size. As the book was large, it is expected to take 10 + minutes.
Have patience, and do not immediately assume something is wrong.

