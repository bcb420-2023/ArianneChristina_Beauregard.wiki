# Assignment 2 - Differential Gene expression and Preliminary ORA

# Time
Estimated time: 12h

Actual time: About 10h

# Steps
## Differential Gene Expression
- Saved normalized expression set and sample data from Assignment 1 into RDA file
- MDS plot to determine factors and define model for analysis
- Used edgeR for differential analysis
    - chose edgeR as it id designed for differential expression analysis of RNA-seq expression profiles with biological replicates

## Threshold over-representation analysis
- Thresholded gene set enrichment analysis for genes that were significantly up-regulated or down-regulated
- Used PANTHER initially, decided to use g:Profiler instead so I could do it within R
- Interpretation of results

# Issues
- Adding figure captions
    - added fig.cap = "my caption", didn't show up
    - Solution: manually added captions with out using fig.cap option 

# Submission
To check if it compiles: 
```
docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/name_of_rmd.Rmd',output_file='/home/rstudio/projects/name_of_html.html')" > processing_output_filename
```

# References
- Robinson, Mark D, Davis J McCarthy, and Gordon K Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26 (1): 139–40. https://doi.org/10.1093/bioinformatics/btp616.
- Kolberg, Liis, Uku Raudvere, Ivan Kuzmin, Jaak Vilo, and Hedi Peterson. 2020. “Gprofiler2– an r Package for Gene List Functional Enrichment Analysis and Namespace Conversion Toolset g:profiler.” F1000Research 9 (ELIXIR) (709).