# Objective
- Familiarize with Docker

# Time
Estimated time: 2h

Actual time: 1h

# Steps
## Create own Docker image built from course base Docker image:
First, I created a new Dockerfile in my repository (path: "C:\Users\Arianne\Desktop\bcb420\ArianneChristina_Beauregard"). This is the code in the Dockerfile:

```
FROM risserlin/bcb420-base-image:winter2023

# install DESeq2
RUN R -e "BiocManager::install('DESeq2')"

# install pheatmap
RUN R -e "install.packages('pheatmap')"
```

The first line builds the imgae from the [bcb420-base-image](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image). The following lines install the packages `DESeq2` and `pheatmap`.

## Build and run new image
To build the new image, run:
```
docker build "C:\Users\Arianne\Desktop\bcb420\ArianneChristina_Beauregard -t container1"
```
The `-t` option was added to change the tag name of the new image to container1

To run the image, run:
```
docker run -e PASSWORD=changeit -p 8787:8787 container1
```

## Create RNotebook
Using the image, created an RNotebook that does the following:
    - create a 5 by 10 matrix of random integers
    - define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
    - define row names as gene1, gene2, gene3 ...
    - compute the fold change for each gene.

Pushed Docker file and RNotebook to repo

# Issues and Troubleshooting
Initially had an error when first building from Dockerfile (likely because of quotations)
Code was initially `RUN R -e "BiocManager::install("DESeq2")"`, but ran into to error. Changed double quotes for DESeq2 to single quotes and it ran.

# Conclusions

# References

