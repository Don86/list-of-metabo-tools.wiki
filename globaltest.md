# `Globaltest`

This gets used in the `Pathway (enrichment) analysis`[sic] and `metabolite set enrichment` module of MetaboAnalyst.ca. This hypothesis test addresses a "group" of genes as the unit of study rather than individual genes themselves, allowing groups of genes of different sizes to be compared. The test gives one p-value for the group, not a p-value for each gene. The `globaltest` is simply carried over to metabolomics. 
* The point is to determine whether the aggregate gene expression pattern of a whole group of genes is related to some clinical outcome (which can be a continuous or categorical variable). 
* It doesn't matter if, within a group, some genes are up- or down-regulated, or a mix of both are present.
* Returns a p-value of significance. 

ref: https://academic.oup.com/bioinformatics/article/20/1/93/229017