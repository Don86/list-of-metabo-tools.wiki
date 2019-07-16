# MA.ca: Pathway (enrichment) Analysis

Available in the *Pathway Analysis* module of MetaboAnalyst.ca.

(src: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2896187/)

Pathway enrichment investigates the enrichment of pre-defined "subnetworks" of metabolic pathways, instead of the individual metabolites themselves. Thus the unit of study becomes the metabolic (sub)network. 

There are 2 kinds of pathway enrichment analysis available:
1. Using just a list of compounds. This will be glossed over because option 2. is far superior.
2. Using a table of (concentration/AUC/intensity...) values, with samples on the row names and compounds on the column names. Samples can be grouped, but this accepts only two experimental groups per run (i.e. only 1 pairwise comparison).

## 2. From a table of values

There are two methods of assessing significance of enrichment: `Global Test`, or `global ANCOVA`. The pros and cons of either of each are being assessed. 

There are also two ways of assessing node "importance" via topological (i.e. graph theoretic) methods: *relative-between-ness centrality* or *out-degree centrality*. However, topological methods may not be as relevant to metabolomics because the biological importance of a node has no direct relationship to how many other nodes it's connected to. At best, these topological measures will only flag out "hub" nodes. 

### Output

This returns a table with the columns:
 * Pathway name: common pathway name. 
 * Match status: number of hits/ number of compounds in that pathway
 * `p`, `-log(p)`, `Holm p`, `FDR`: various incarnations of the p-value, of which `FDR` is of primary interest.
 * `Impact`: A topological measure of "pathway impact", depending on the algorithm selected. I personally wouldn't pay too much attention to this, because the impact of a pathway should be the result of an actual biological analysis, not from a graph-theoretic computation.