# [MS-Dial](http://prime.psc.riken.jp/Metabolomics_Software/MS-DIAL/)

## Overview of MS-Dial Pipeline
1. Convert raw instrument data (e.g. Agilent `.d`, Thermo `.raw`, `.cdf` etc...) into an `Analysis Base File (ABF)` format, using [`Reifycs file converter`](https://www.reifycs.com/AbfConverter/index.html) (tool written by the same developers of `MS-dial`; Windows only). 
2. Perform analysis in `MS-Dial`. e.g. GCMS, LCMS. 
3. Output: table format (`.txt`), NIST MS format (MSP)
4. Further statistics and analysis

More to come when doing testing with test data.