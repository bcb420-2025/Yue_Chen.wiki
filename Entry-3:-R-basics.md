In this journal I'm going to write down the process I practice basic R commands.
# Task 1,2: Installing R
- Done. R and R studio is already installed in my computer.
# Task 3: Installing docker
I encountered an issue when I tried to install docker in my other computer:
"Could not connect to R studio session on R studio server"
I searched online and did:
```
docker run --rm -it --pull always -p 8787:8787 rocker/tidyverse:latest
```
Seems like my password was set to "iechahkaiPez7aeb". Now I can access the web docker page.
- Done. Can access docker in edge now.
# Task 4: Create your first notebook using Docker
- Done. Created a notebook called "R basics"
# Task 5: Experiment with RStudio and packages
- Done.
- First, I use this command to download the package:
```
install.packages("seqinr",repos="https://cran.rstudio.com/")   
```
- Then, I import the library and run the code:
```
seqinr::words(3, c("A", "G", "C", "U"))
```
The result is like:
![image](https://github.com/user-attachments/assets/11cc35dd-0c9e-4c8d-804c-5d5bb1bc7b0a)
# Task 6: Git
- Cloned the Exercise-BasicSetup to my docker
```
https://github.com/hyginn/R_Exercise-BasicSetup.git
```

