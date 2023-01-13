# Objective

# Time
Estimated time: 2h

Actual time: 

# Steps
1. Download and install docker
2. Create a new image and container from the bcb420 Dockerfile
    - Run this command:
``` docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023 ```
    - Open browser to localhost:8787
    - Enter username and password to RStudio

# Results
- Docker installed


# Issues and Troubleshooting
- I am using an M1 mac, so the command above did not work. I added ```--platform linux/amd64``` to the command, but this did not solve the issue. 
the docker run --platform linux/amd64 -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023


# References
https://bcb420-2023.github.io/R_basics/r-install.html#r_docker