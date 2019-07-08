## Tutorials

* *List coming soon*, or refer to the sidebar on the right.

## List of Metabolomics Tools

A non-exhaustive list of open source metabolomics tools. If they're not here, they're either (a) deprecated (b) obscure enough that other major platforms don't use them, or (c) so difficult to find that they're probably not commonly used, which is in itself a good indicator of usefulness. 

Click on the title of each tool for more details (if more details are required/available), or refer to the sidebar on the right.

* [**AMDIS**](https://github.com/Don86/list-of-metabo-tools/wiki/amdis) - point-and-click software that searches NIST for metabolite profiling. Does **not** do quantitation. 

* **Biosigner** - R package. Uses some machine learning methods to discover molecules which effectively discriminate between case and condition. Paradoxically, if you know enough about ML to use this package effectively, you probably don't need it (not when you can use the more powerful `caret`). https://bioconductor.org/packages/release/bioc/html/biosigner.html. 

* **CAMERA** - R package. Does a bunch of peak-annotation. However, I've heard repeated warnings about its efficacy, and it has `Build:error` on its Github readme.

* **EL-MAVEN** - Free, open-source, GUI software, available for Windows or Mac. Does peak alignment, grouping, automated annotation (with reference to an external database or uploaded compounds list), isotope detection, and basic statistical analysis. 

* **GC-Autofit** - Web app. Identifies and quantifies spectra from GC-MS. 

* **KEGG Mapper** - Given a set of compounds of interest with their associated KEGG Ids, identifies them on a KEGG Map. https://www.genome.jp/kegg/mapper.html

* [**MetFrag**](https://github.com/Don86/list-of-metabo-tools/wiki/metfrag) - Annotates peak data by looking up your online database of choice (e.g. KEGG, HMDB, etc). Available as a web app (GUI), command line tool, or R package. 

* **MetExplore** - Web app for exploring networks (has APIs!). Looks like an online version of Cytoscape. This got used to write a pathway enrichment tool for human metabolite network for W4M, within PheNoMeNal.
https://metexplore.toulouse.inra.fr/index.html/index.php

* [**MetaboAnalyst**](https://github.com/Don86/list-of-metabo-tools/wiki/metaboanalyst) - Available as a web app or R package. Performs analysis on data that's already for analysis, with some data processing tools as well. A really well-established tool (i.e. it does what it says it does extremely well).

* **MSnbase** - R package for metabolomics and proteomics data processing. Strong overlap with `xcms`, so much so that if `xcms` is included, then there's no need for `MSnbase`.

* [**Mzmine 2**](https://github.com/Don86/list-of-metabo-tools/wiki/mzmine2) - A tool kit for mass-spectrometry data processing (e.g. peak normalization/identification/alignment) and analysis (e.g. plotting, PCA, clustering), with the main focus on LC-MS data. 

* **MS Dial v3.7** - "*MS-DIAL is a universal program for untargeted metabolomics and lipidomics supporting any type of chromatography/mass spectrometry methods (GC/MS, GC-MS/MS, LC/MS, and LC-MS/MS etc.).*" Does peak detection, deconvolution, alignment, and identification, and probably some downstream stats as well. 

* **msconvert (ProteoWizard)** - converts metabolomics file formats into other metabolomics file formats, e.g. `.d` to `.mzML`. 

* [**xmcs-online**](https://github.com/Don86/list-of-metabo-tools/wiki/xcms-online) -"*Preprocesses GCMS or LCMS data for high-throughput, untargeted analyte profiling*". A web-based version of the `xcms` R package; probably has fewer capabilities. 