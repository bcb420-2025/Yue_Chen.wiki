At the start of this semester, the main board in my pc was broken, in which case I have to switch to my ROG laptop. Because of the lower performance, I think I would need longer time to run the codes.

Okay, let's back to the course material. To set up the entire work place, I requested to create my own repo and start to write down this first wiki journal of mine.

I went to [this link](https://docs.docker.com/get-started/get-docker/?_gl=1*rmegux*_gcl_au*NTIxMzk5NTY2LjE3MzY0ODM2NDM.*_ga*MjA5OTM4MjA5NS4xNzM2NDgzNjQz*_ga_XJWPQMJYHQ*MTczNjUyNTIxNy4yLjEuMTczNjUyNjQyNS40My4wLjA.) to download docker. The installation step was easy to follow, except one thing: DON'T CLICK RESTART AND CONTINUE! I didn't save my work before clicking at the button unconsciously(I thought is was a simple finish button). Be cautious!

I tried to open docker desktop, which was installed few minutes ago, but no response. Seems like an error occurred. I found that it is because I hadn't add myself to the docker-user group. The problem was fixed by re-logging windows. 

Then, I went to my windows terminal and do the following command:
```
docker pull risserlin/bcb420-base-image
```
