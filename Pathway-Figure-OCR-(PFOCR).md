## Pathway Figure OCR (PFOCR)

[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

**Pathway Figure OCR (PFOCR)** is a collection of gene sets extracted from biological pathway figures published in the scientific literature. PFOCR is available as an API in BTE and via [a Shiny app](https://gladstone-bioinformatics.shinyapps.io/shiny-25years/) (wait a bit for it to load).

* TRAPI endpoint: https://api.bte.ncats.io/v1/query/
* Smart API Registry link: https://smart-api.info/registry?q=edeb26858bd27d0322af93e7a9e08761

**_Use Cases_** - PFOCR adds entities, links and context for various query paths in [BTE](../BioThings-Explorer-(BTE)). See https://github.com/NCATSTranslator/testing/ for example tests.

 * Query demo: https://pending.biothings.io/pfocr

**_Knowledge Providers Accessed_** - PFOCR is a source of knowledge itself and will also be used to rank/sort paths in [BTE](../BioThings-Explorer-(BTE)) and may be adaptable to other ARAs and/or applications). As part of PFOCR's construction, it accesses the following sources:

 * PubMed Central https://www.ncbi.nlm.nih.gov/pmc/
 * PubTator https://www.ncbi.nlm.nih.gov/research/pubtator/
 * HGNC https://www.genenames.org/

**_Source Code_**
* All source code is in https://github.com/wikipathways/pathway-figure-ocr

**_External Documentation_** 
* [Codebook](https://github.com/wikipathways/pathway-figure-ocr/blob/master/codebook.md) and [latest paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02181-2)
