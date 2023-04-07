# Assignment 3 - Data set Pathway and Network Analysis
# Time
Estimated time: 12 hours

Actual time: 10-12 hours

# Steps
## Non-thresholded Gene set Enrichment Analysis with GSEA
- Saved results of the differential analysis in Assignment 2 into rda file
- Obtained ranked gene list
    - To determine rank, used $log_{10}$ P-value, multiplied by the sign of the log fold change of expression
- Used GSEA (v4.3.2 for Mac) to conduct the gene set enrichment analysis on each of the ranked lists
- Compared results with results from Assignment 2

## Visualisation your GSEA results in Cytoscape
- Using the GSEA results, I created an enrichment map using EnrichmentMap in Cytoscape
- Used AutoAnnotate to cluster gene sets
- Created a summary network of themes

## Interpret results
- Compared results with original paper (Borrego et al., 2021)
- Further analysed genes in Sterol Metabolic Process GO Biological Process [GO:0016125](http://amigo.geneontology.org/amigo/term/GO:0016125)
    - Used GeneMANIA to create gene network

## Results
[Link to Assignment 3](https://github.com/bcb420-2023/ArianneChristina_Beauregard/blob/main/Assignment3/A3_ArianneBeauregard.nb.html)

## Issues and Troubleshooting
- Gene set names would be very long on EnrichmentMap, for example, GUANINE DEGLYCATION, METHYLGLYOXAL REMOVAL%GOBP%GO:0106045
    - Solution: When creating the enrichment map, select "Parse baderlab names in GMT file" in Advanced Options
- When creating the gene network with GeneMANIA, it took awhile to figure out how to annotate the network
    - Solution: At the node table, there was an option "Import Table to File...", was able to import table with logFC and p-value
- Cytoscape app would sometimes stop working
    - Solution: Saved work regularly

## Submission
To check if it compiles: 
```
docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/name_of_rmd.Rmd',output_file='/home/rstudio/projects/name_of_html.html')" > processing_output_filename
```

## References
- Borrego, Stacey L., Johannes Fahrmann, Jue Hou, Da-Wei Lin, Bruce J. Tromberg, Oliver Fiehn, and Peter Kaiser. 2021. “Lipid Remodeling in Response to Methionine Stress in MDA-MBA-468 Triple-Negative Breast Cancer Cells.” Journal of Lipid Research 62: 100056. https://doi.org/https://doi.org/10.1016/j.jlr.2021.100056.
- Kucera, Mike, Ruth Isserlin, Arkady Arkhangorodsky, and Gary D Bader. 2016. “AutoAnnotate: A Cytoscape App for Summarizing Networks with Semantic Annotations.” F1000Res. 5 (July): 1717.
- Merico, Ruth AND Stueker, Daniele AND Isserlin. 2010. “Enrichment Map: A Network-Based Method for Gene-Set Enrichment Visualization and Interpretation.” PLOS ONE 5 (11): 1–12. https://doi.org/10.1371/journal.pone.0013984.
- Shannon, Paul, Andrew Markiel, Owen Ozier, Nitin S Baliga, Jonathan T Wang, Daniel Ramage, Nada Amin, Benno Schwikowski, and Trey Ideker. 2003. “Cytoscape: A Software Environment for Integrated Models of Biomolecular Interaction Networks.” Genome Research 13 (11): 2498–2504.
- Warde-Farley, David, Sylva L Donaldson, Ovi Comes, Khalid Zuberi, Rashad Badrawi, Pauline Chao, Max Franz, et al. 2010. “The GeneMANIA Prediction Server: Biological Network Integration for Gene Prioritization and Predicting Gene Function.” Nucleic Acids Res. 38 (Web Server issue): W214–20.