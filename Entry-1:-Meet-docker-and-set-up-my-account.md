At the start of this semester, the motherboard in my pc was broken, in which case I have to switch to my ROG laptop. Because of the lower performance, I think I would need longer time to run the codes.

Okay, let's back to the course material. To set up the entire work place, I requested to create my own repo and start to write down this first wiki journal of mine.

I went to [this link](https://docs.docker.com/get-started/get-docker/?_gl=1*rmegux*_gcl_au*NTIxMzk5NTY2LjE3MzY0ODM2NDM.*_ga*MjA5OTM4MjA5NS4xNzM2NDgzNjQz*_ga_XJWPQMJYHQ*MTczNjUyNTIxNy4yLjEuMTczNjUyNjQyNS40My4wLjA.) to download docker. The installation step was easy to follow, except one thing: DON'T CLICK RESTART AND CONTINUE! I didn't save my work before clicking at the button unconsciously(I thought is was a simple finish button). Be cautious!

I tried to open docker desktop, which was installed few minutes ago, but no response. Seems like an error occurred. I found that it is because I hadn't add myself to the docker-user group. The problem was fixed by re-logging windows. 

Then, I went to my windows terminal and do the following command:
```
docker pull risserlin/bcb420-base-image
docker run -e PASSWORD=changeit --rm ^
-v %cd%:/home/rstudio/projects ^
-p 8787:8787 ^
risserlin/bcb420-base-image:winter2025
```
Seems like I got some error:
![image](https://github.com/user-attachments/assets/ed09251d-c02a-4aed-a900-e8e2144cad9a)
I ignored that and tried to [this link](http://localhost:8787/). I put the username: RStudio with the password: changeit inside, and the interface shows up like this: 
![image](https://github.com/user-attachments/assets/80f60b8a-3431-422e-9a6b-d978c570a120)
Also, I checked my docker and I can now see all the course images. (WOO-HOO!)