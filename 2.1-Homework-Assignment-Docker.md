# Objective
- Familiarize with Docker

# Time
Estimated time: 2h

Actual time: 

# Steps
- Create own Docker image built from the course base docker image [bcb420-base-image](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image)
- Add additional libraries to the image:
    - [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)
    - [pheatmap](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf)
- Create a container with Docker image
- Use image to create a basic RNotebook that does the following-
    - create a 5 by 10 matrix of random integers
    - define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
    - define row names as gene1, gene2, gene3 ...
    - compute the fold change for each gene.
- Push Docker file and basic RNotebook to repo

# Results
Still trying to get docker to work, will do once working

# Issues and Troubleshooting

# Conclusions

# References

