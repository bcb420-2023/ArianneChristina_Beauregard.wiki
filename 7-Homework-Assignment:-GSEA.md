# GSEA

## Steps
1. Downloaded mesenchymal vs immuno rank file
2. Downloaded [Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt](http://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt)
3. Ran GSEAPreranked using ranked file and genesets
    - maximum geneset size of 200
    - minimum geneset size of 15
    - Set Collapse/Remap to gene symbols to No_Collapse (to use dataset as is)


## Questions
1. Explain the reasons for using each of the above parameters.

Setting the geneset size to the range 15-200 prevents finding significantly enriched genesets that are either too specific or too broad.

## Top gene sets for subtypes
### Mesenchymal
Geneset: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
* P-value: 0.0
* ES: 0.8635254
* NES: 2.5300958
* FDR: 0.0
* Number of genes in leading edge = size $\times$ leading edge tags percentage = 145 $\times$ 0.57 $\approx$ 83
* Top gene associated with geneset: FBN1


### Immunoreactive
Geneset: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE
* P-value: 0.0
* ES: -0.85694104
* NES: -2.8794117
* FDR: 0.0
* Number of genes in leading edge = size $\times$ leading edge tags percentage = 79 $\times$ 0.73 $\approx$ 58
* Top gene associated with geneset: PROCR