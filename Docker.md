# Task 2: Download and Install Docker, Create new image and container

## STEPS Completed:

## 1. Installing Docker

_**Time Taken: 15 minutes**_

* Followed this website to download Docker for [Windows](https://docs.docker.com/desktop/setup/install/windows-install/).
* I used this [video](https://www.youtube.com/watch?v=JBEUKrjbWqg) resource for additional help.
* It took around 5 minutes to install. Unpacking the files took the longest.

* To check if the installation was successful, I tried this command:
<img width="479" height="64" alt="image" src="https://github.com/user-attachments/assets/4890fb39-eaac-452e-bc6d-cb0766ad4641" />


* On installing, click Agree to these terms and conditions:
<img width="975" height="600" alt="image" src="https://github.com/user-attachments/assets/d70182fd-ecbc-45a4-8cd2-7e144597f9a4" />

* On prompting to login, I chose to login via my Github account and granted permission as below:
<img width="975" height="1085" alt="image" src="https://github.com/user-attachments/assets/3c725f35-b7cb-4dbb-b2f9-62fa445c38d8" />

## 2. Pulling the image

**_Time Taken: 20 minutes_**

* I searched for the given URL on Github, and found the command to pull:
* <img width="1496" height="845" alt="image" src="https://github.com/user-attachments/assets/a52dcda6-7283-4e56-bde4-41aa7983116b" />

* I opened the terminal and ran the following command:

> docker pull risserlin/bcb420-base-image:winter2026

* The downloading took around 10 minutes
<img width="975" height="595" alt="image" src="https://github.com/user-attachments/assets/458d4a13-c4b9-423a-af0e-87b45b53c787" />

 and after downloading you see that the pull has been complete:
<img width="1036" height="765" alt="image" src="https://github.com/user-attachments/assets/69ff1cfa-4557-4014-9f5a-4930b3c3d4ca" />


* I checked if the image had been pulled successfully:
<img width="1919" height="106" alt="image" src="https://github.com/user-attachments/assets/2ec4b912-fabb-4d84-a635-4b9a78a69e26" />

## 3. Creating a Container from the image

**_Time Taken: 10 minutes_**

* I ran the following command in Windows Terminal:
> docker run -e PASSWORD=changeit -v "${PWD}":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026

However, I got the following error:

> docker: Error response from daemon: create ${PWD}: "${PWD}" includes invalid characters for a local volume name, only "[a-zA-Z0-9][a-zA-Z0-9_.-]" are allowed. If you intended to pass a host directory, use absolute path

> Run 'docker run --help' for more information

I modified the code and ran:
<img width="1792" height="392" alt="image" src="https://github.com/user-attachments/assets/23748502-fb76-4933-9745-93a40082011c" />

This launched a container from that image, which can be verified in the Docker application:
<img width="1524" height="481" alt="image" src="https://github.com/user-attachments/assets/6fe98f3d-f95d-4400-a79b-3652d432ec63" />

On running this command it  launched RStudio Server inside the container and mounted my current working directory so I can save files.

## 4. Launching RStudio
**_Time Taken: 2 minutes_**

I logged into http://localhost:8787 with username rstudio and my password. This launched RStudio:
<img width="1919" height="925" alt="image" src="https://github.com/user-attachments/assets/d9c153a1-671d-450e-ad44-30bb82c85fca" />


## NOTES:
The installation process and pulling the image took more than 5 minutes each.

## New Learnings:
1. How to install docker and create an account.
2. How to pull an image and create a container from it.


## Final Thoughts:
Start installation in advance and have patience during installation.
