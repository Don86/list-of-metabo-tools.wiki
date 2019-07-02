# MetaboAnalyst: Metabolite Set Enrichment Analysis

Available in the **Enrichment Analysis** module of `MetaboAnalyst.ca`. 

(src: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2896187/)

MSEA investigates the enrichment of pre-defined groups of related metabolites ("metabolite sets"), instead of individual metabolites themselves. The unit of study is then a metabolite set. A group of metabolites are considered to constitute a *metabolite set* if:

1. They're involved in the same biological processes (e.g. metabolic pathway)
2. Changed significantly under the same (study) conditions
3. Present in the same locations such as organs, tissues, cellular organelles

These metabolite sets are curated and provided by the good folks behind `MetaboAnalyst.ca`.

3 kinds of analysis methods: 
1. Overrepresentation analysis (ORA)
2. Single sample profiling (SPP)
3. Quantitative enrichment analysis (QEA)

Note that the output of all three is largely in a similar format. The outputs are generally a list of metabolite sets with:

  * `Total` : number of compounds within that metabolite set
  * `Hits`: number of compounds from the input list of compound names found within that metabolite set
  * `Expect`: The expected number of hits that would occur by random chance. 
  * `p-value`: p-value, as computed by different methods for ORA, SPP or QEA respectively. 
  * `Holm P` and `FDR`: The *Bonferroni* corrected *P*-value and FDR are also presented for multiple comparisons correction

Note that the `barchart` view has a "fold-change" axis: this is `hits`/`expect`, i.e. the number of observed hits/the number of expected hits (that would have resulted just from random chance. 

## 1.  ORA

Uses a hypergeometric test (see Appendix) to evaluate whether a particular metabolite set. The *P*-value from ORA indicates the *probability of seeing at least a particular number of metabolites from a certain metabolite set*, from the input compound list. **Note that `MetaboAnalyst.ca` does not account for underrepresentation**.

### Input
  * a list of compound names
  * User-selected metabolite sets of interest

## 2.  SPP

Motivation: in common biofluids like blood, urine or CSF, normal concentration ranges are known for many metabolites. We'd then like to know whether certain metabolite concentrations in a given sample are significantly changed from their normal ranges.

### Input
  * a list of compound names and their observed concentrations (e.g. in micromols per litre)
  * User-selected metabolite sets of interest

## 3. QEA

### Input
* a table of metabolites (column names) and individual samples (rows). The table is populated with concentration data. The first column is normally an experimental group of some kind (e.g. case control); note that QEA can only accept 2 groups at a time. Experimental groupings can be discrete or continuous.
* User-selected metabolite sets of interest

The MSEA back end uses the `globaltest` algo:

1. supports binary, multiclass, and continuous phenotype labels
2. computationally efficient as the *P*-values can be calculated based on the *Q*-stat’s asymptotic distribution, which appears to work well with both large and small sample sizes.

## Appendix

The hypergeometric test uses the hypergeometric distribution to calculate the statistical significance of having drawn a specific *k* successes (out of *n* total draws) from a population of size *N*. In overrepresentation analysis, the hypergeometric p-value is calculated as the probability of randomly drawing *k* or more successes from the population in *n* total draws. 