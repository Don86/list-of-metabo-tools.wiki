# [MS-Dial](http://prime.psc.riken.jp/Metabolomics_Software/MS-DIAL/)

## Overview of MS-Dial Pipeline
1. Convert raw instrument data (e.g. Agilent `.d`, Thermo `.raw`, `.cdf` etc...) into an `Analysis Base File (ABF)` format, using [`Reifycs file converter`](https://www.reifycs.com/AbfConverter/index.html) (tool written by the same developers of `MS-dial`; Windows only). 
2. Perform untargeted analysis in `MS-Dial`. e.g. GCMS, LCMS. This involves setting a lot of parameters, e.g. peak width, MS thresholds, etc. Parameter setting is not too difficult. From demonstration, this step does all peak <verb> steps, which can be time-consuming (a few minutes per `.abf` file, which can add up to hours for hundreds of files).
3. Output: various visualizations (scatter plots, EICs) on screen, various output formats, table format (`.txt`), NIST MS format (MSP), etc. 
4. Further statistics and analysis as required. 