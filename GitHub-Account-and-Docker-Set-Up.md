I have never used GitHub before. The most I did was pull branches from the BCH441 repository, so this will be quite a learning curve for me.

For the set-up...

# GitHub
1. Posted an issue in [student_wiki](https://github.com/bcb420-2021/Student_Wiki/issues) with my username, later got added to the organization with my own repo

2. In my repo, I went to the wiki tab and started writing (hopefully, I am doing it right)

3. Added my wiki link to my repo's homepage and [student_wiki wiki](https://github.com/bcb420-2021/Student_Wiki/wiki)

4. I skipped the [general course prep](https://bcb420-2021.github.io/General_course_prep/index.html) because I had already gone through them for BCH441

5. For R basics, I am going through the courses offered on DataCamp. They have accompanying exercises that reinforce my understanding
** BUT I do need to become accustomed to Docker (I am not sure what that even is)

6. I had also gone through many of the [bioinfo basics](https://bcb420-2021.github.io/Bioinfo_Basics/) in BCH441, so I skipped those as well. I think the only one I didn't get to is GEO2R which I will take a look at soon

# Docker
1. Downloaded Docker installer from [here](https://www.docker.com/products/docker-desktop)

2. Installed Docker, and needed to restart my computer. Upon doing so, I was told to install a Windows Subsystem for Linux (WSL)

3. I followed [this guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10#step-4---download-the-linux-kernel-update-package), choosing [Ubuntu 20.04 LTS](https://www.microsoft.com/en-ca/p/ubuntu-2004-lts/9n6svws3rx71?rtc=1&activetab=pivot:overviewtab) as my Linux distribution

4. Docker finally opened, and I made a new ID (infinitycent) and chose free plan

5. I opened PowerShell, then copied the following, using [this](https://bcb420-2021.github.io/R_basics/r-install.html#r_docker) as a guide:
`cd C:\Users\peree\Documents\BCB420`

`docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2021`

6. I can see the container running in Docker Desktop, so I believe I'm done

# Creating first notebook using Docker

1. From the same tutorial above, I navigated to localhost:8787 in my browser and entered the credentials (user: rstudio, pass: changeit) **side note: this R console is NOT the same as what I have on my machine

2. To create notebook: File -> New -> R Notebook (first time using Notebooks -- very cool!)

3. Saved Notebook as AlexRNotebook in projects



My [BCH441 journal](http://steipe.biochemistry.utoronto.ca/abc/students/index.php/User:Alex_Daiejavad/Journal) contains all of my notes on these past units.

I am going to keep all of my **lecture notes** in OneNote and all of my code/process/progress here, on Github. The main reason is to prevent clutter and also because I'm unsure of how to insert the lecture slides onto here.