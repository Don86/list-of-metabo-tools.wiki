## List of Metabolomics Tools

** In progress**

A non-exhaustive list of open source metabolomics tools. If they're not here, they're either (a) deprecated (b) obscure enough that other major platforms don't use them, or (c) so difficult to find that they're probably not commonly used, which is in itself a good indicator of usefulness. 

Click on the title of each tool for more details (if more details are required/available), or refer to the sidebar on the right.

### Tool Recommendation for Galaxy Aus
Next to each tool title is a number in brackets like so: [10], ranging from 1 to 10. This is my personal recommendation on whether or not this should be included in Galaxy Aus. 
 * 10 is "highly recommended". 
 * 1 means "low recommendation".

See notes on tool recommendation below, after the list. 

## The List

* [**AMDIS**](https://github.com/Don86/list-of-metabo-tools/wiki/amdis)[10] - point-and-click software that searches NIST for metabolite profiling. Does **not** do quantitation. 

* **Biosigner**[5] - R package. Uses some machine learning methods to discover molecules which effectively discriminate between case and condition. Paradoxically, if you know enough about ML to use this package effectively, you probably don't need it (not when you can use the more powerful `caret`). https://bioconductor.org/packages/release/bioc/html/biosigner.html. 

* **CAMERA**[3] - R package. Does a bunch of peak-annotation. However, I've heard repeated warnings about its efficacy, and it has `Build:error` on its Github readme.

* **GC-Autofit**[1] - Web app. Identifies and quantifies spectra from GC-MS. Has one fatal flaw: you need to sign in to use it, but the "log in" links don't work.

* **KEGG Mapper**[10] - Given a set of compounds of interest with their associated KEGG Ids, identifies them on a KEGG Map. https://www.genome.jp/kegg/mapper.html

* [**MetFrag**](https://github.com/Don86/list-of-metabo-tools/wiki/metfrag)[10] - Annotates peak data by looking up your online database of choice (e.g. KEGG, HMDB, etc). Available as a web app (GUI), command line tool, or R package. 

* [**MetaboAnalyst**](https://github.com/Don86/list-of-metabo-tools/wiki/metaboanalyst)[N/A] - Available as a web app or R package. Performs analysis on data that's already for analysis, with some data processing tools as well. A really well-established tool (i.e. it does what it says it does extremely well).

* **MSnbase**[4] - R package for metabolomics and proteomics data processing. Strong overlap with `xcms`, so much so that if `xcms` is included, then there's no need for `MSnbase`.

* **Mzmine 2**[9] - A tool kit for mass-spectrometry data processing (e.g. peak normalization/identification/alignment) and analysis (e.g. plotting, PCA, clustering), with the main focus on LC-MS data. 

* **MS Dial** - "*MS-DIAL is a universal program for untargeted metabolomics- and lipidomics supporting any type of chromatography/mass spectrometry methods (GC/MS, GC-MS/MS, LC/MS, and LC-MS/MS etc.).*"

* **ProteoWizard - msconvert**[10] - converts metabolomics file formats into other metabolomics file formats, e.g. `.d` to `.mzML`. `ProteoWizard` actually has other tools as well, it's just that `msconvert` is the most commonly used one. Available on Linux or Windows only. 

* [**xmcs-online**](https://github.com/Don86/list-of-metabo-tools/wiki/xcms-online)[10] -"*Preprocesses GCMS or LCMS data for high-throughput, untargeted analyte profiling*". A web-based version of the `xcms` R package; probably has fewer capabilities. I'm recommending the `xcms` engine for inclusion in Galaxy Aus.


* **MetExplore**[8] - Web app for exploring networks (has APIs!). Looks like an online version of Cytoscape. This got focused into a pathway enrichment tool for human metabolite network for W4M, within PheNoMeNal.
https://metexplore.toulouse.inra.fr/index.html/index.php


## Notes: Tool recommendation

My recommendation is based on:
* a little bit on how well the tool does what it says it does
* a lot on whether the tool even works at all
* Also a lot on whether the tool is written in a code base that is still being supported. 
Note that I don't actually know what can or cannot be subsumed into the Galaxy web app, so I'm just assuming that everything can be included. 

In general, I highly recommend tools that *do one thing, and do it very well*. An example is `MetFrag` (somewhat - I'm not actually sure if `MetFrag` is superior to `AMDIS` in quality of results), or `msconvert`.

I can't really make any statements about *how well* the tool does what it says it does, nor do I really want to, because developers (generally) don't tell users which tools they should be using. The developer's job is (generally) to provide options, not take them away. Users don't even usually assess a tool based on efficacy - ease-of-use and ease-of-learning are actually much more important factors. 