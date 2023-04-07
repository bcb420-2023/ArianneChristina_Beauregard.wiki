# Assignment 3 - Data set Pathway and Network Analysis
## Time
Estimated time: 12 hours

Actual time: 10-12 hours

## Steps
1. Non-thresholded Gene set Enrichment Analysis with GSEA
2. Visualisation your GSEA results in Cytoscape
    - Used EnrichmentMap to create enrichment map
    - Used AutoAnnotate to cluster gene sets
3. Interpret results
    - Used GeneMANIA to create gene network for Sterol Metabolic Process GO Biological Process [GO:0016125](http://amigo.geneontology.org/amigo/term/GO:0016125)

## Results
[Link to Assignment 3](https://github.com/bcb420-2023/ArianneChristina_Beauregard/blob/main/Assignment3/A3_ArianneBeauregard.nb.html)

## Issues and Troubleshooting
- Gene set names would be very long on EnrichmentMap, for example, GUANINE DEGLYCATION, METHYLGLYOXAL REMOVAL%GOBP%GO:0106045
    - Solution: when creating the enrichment map, select "Parse baderlab names in GMT file" in Advanced Options
- When creating the gene network with GeneMANIA, it took awhile to figure out how to annotate the network
    - At the node table, there was an option "Import Table to File...", was able to import table with logFC and p-value

## Submission
To check if it compiles: 
```
docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/name_of_rmd.Rmd',output_file='/home/rstudio/projects/name_of_html.html')" > processing_output_filename
```

## References
- Kucera, Mike, Ruth Isserlin, Arkady Arkhangorodsky, and Gary D Bader. 2016. “AutoAnnotate: A Cytoscape App for Summarizing Networks with Semantic Annotations.” F1000Res. 5 (July): 1717.
- Merico, Ruth AND Stueker, Daniele AND Isserlin. 2010. “Enrichment Map: A Network-Based Method for Gene-Set Enrichment Visualization and Interpretation.” PLOS ONE 5 (11): 1–12. https://doi.org/10.1371/journal.pone.0013984.
- Shannon, Paul, Andrew Markiel, Owen Ozier, Nitin S Baliga, Jonathan T Wang, Daniel Ramage, Nada Amin, Benno Schwikowski, and Trey Ideker. 2003. “Cytoscape: A Software Environment for Integrated Models of Biomolecular Interaction Networks.” Genome Research 13 (11): 2498–2504.
- Warde-Farley, David, Sylva L Donaldson, Ovi Comes, Khalid Zuberi, Rashad Badrawi, Pauline Chao, Max Franz, et al. 2010. “The GeneMANIA Prediction Server: Biological Network Integration for Gene Prioritization and Predicting Gene Function.” Nucleic Acids Res. 38 (Web Server issue): W214–20.