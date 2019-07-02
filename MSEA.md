# MetaboAnalyst: Metabolite Set Enrichment Analysis

(src: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2896187/)

A group of metabolites are considered to constitute a *metabolite set* if:

1. they're involved in the same biological processes (e.g. metabolic pathway)
2. Changed significantly under the same (study) conditions
3. Present in the same locations such as organs, tissues, cellular organelles

These metabolite sets are curated and provided by the good folks behind `MetaboAnalyst.ca`.

3 kinds of analysis methods: 
1. Overrepresentation analysis (ORA)
2. Single sample profiling (SPP)
3. Quantitative enrichment analysis (QEA)

##1.  ORA

* Uses a hypergeometric test (see Appendix) to evaluate whether a particular metabolite set. 
  is represented more than expected by chance within the given compound list. One-tailed p values are provided after adjusting for multiple testing.

### Input
  * a list of compound names
  * User-selected metabolite sets of interest

### Output
A list of metabolite sets with:

  * `Total` : number of compounds within that metabolite set
  * `Hits`: number of compounds from the input list of compound names found within that metabolite set
  * `Expect`: ?
  * `p-value`: The *P*-value from ORA indicates the *probability of seeing at least a particular number of metabolites from a certain metabolite set*, from the input compound list. 
  * `Holm P` and `FDR`: The *Bonferroni* corrected *P*-value and FDR are also presented for multiple comparisons correction

##2.  SPP

Motivation: in common biofluids like blood, urine or CSF, normal concentration ranges are known for many metabolites. We'd then like to know whether certain metabolite concentrations in a given sample are significantly changed from their normal ranges.

### Input
  * a list of compound names and their observed concentrations (e.g. in micromols per litre)
  * User-selected metabolite sets of interest

### Output
Same as ORA.

##3. QEA



The `globaltest` algo used in MSEA back end:

1. supports binary, multiclass, and continuous phenotype labels
2. computationally efficient as the *P*-values can be calculated based on the *Q*-stat’s asymptotic distribution, which appears to work well with both large and small sample sizes.

## Appendix

hypergeometric test uses the hypergeometric distribution to calculate the statistical significance of having drawn a specific *k* successes (out of *n* total draws) from a population of size *N*. In overrepresentation analysis, the hypergeometric p-value is calculated as the probability of randomly drawing *k* or more successes from the population in *n* total draws.