# Assignment 3 - Data set Pathway and Network Analysis
# Time
Estimated time: 12 hours

Actual time: 10-12 hours

# Steps
1. Non-thresholded Gene set Enrichment Analysis with GSEA
2. Visualisation your GSEA results in Cytoscape
3. Interpret results

# Results
[Link to Assignment 3](https://github.com/bcb420-2023/ArianneChristina_Beauregard/blob/main/Assignment3/A3_ArianneBeauregard.nb.html)

# Issues and Troubleshooting
- Gene set names would be very long on EnrichmentMap, for example, GUANINE DEGLYCATION, METHYLGLYOXAL REMOVAL%GOBP%GO:0106045
    - Solution: when creating the enrichment map, select "Parse baderlab names in GMT file" in Advanced Options
- When creating the gene network with GeneMANIA, it took awhile to figure out how to annotate the network
    - At the node table, there was an option "Import Table to File...", was able to import table with logFC and p-value

# References
Shannon, Paul et al. “Cytoscape: a software environment for integrated models of biomolecular interaction networks.” Genome research vol. 13,11 (2003): 2498-504. doi:10.1101/gr.1239303