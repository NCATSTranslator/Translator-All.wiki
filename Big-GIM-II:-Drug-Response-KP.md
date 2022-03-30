**_Please fill out as specified below:_**

## KP Tool Template
[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

**Multiomic Provider Tool Description** - (include a few sentences describing your tool, a high level explanation what is this tool used for, link to modes of access which will give the metadata about the resource, and a how-to guide for the tools.) See example below.

BigGIM II is KP created/supported/maintained by a Multiomic Provider. Click [here](https://github.com/NCATSTranslator/Translator-All/wiki/KP-Template) to view the Multiomic Provider page.

The BigGIM II KGs includes the following components:

* BigGIM II - Drug response (mutation based):
To understand how different gene mutations are associated with different drug responses, we extracted BigGIM II- Drug response KG (mutation based). Whole Exon Sequencing data (gene mutation data) and drug screening data from GDSC study (Iorio et al., 2016, Cell 166, 740–754. PMID:27397505) were used for knowledge graph constraction.  Resource data were downloaded from https://www.cancerrxgene.org/gdsc1000/GDSC1000_WebResources/Home.html. Based on the mutation status of each gene, cell lines in each tumor type were grouped into either the wild-type group or the mutated group. The significance of the difference in the drug response IC50 values between the two groups was tested using Student T-test. The effect size was measured using the following equation:
        n1 = len(x) # X represents a vector of 
        n2 = len(y)
        s = np.sqrt(((n1 - 1)*(np.std(x))*(np.std(x)) + (n2 - 1) * (np.std(y)) * (np.std(y))) / (n1 + n2 -2))
        d = (np.mean(x) - np.mean(y)) / s
        return(d)

* BigGIM II - Drug response (gene expression based):
To understand how different gene expressions are associated with different drug responses, we developed BigGIM II- Drug response KG (expression-based). Spearman correlations were calculated between the gene expression (RMA gene expression values) and drug response Area Under the Curve (AUC) for cell lines in different tumor types in the GDSC project. The correlations were calculated only if the number of cell lines with both the drug response data and gene expression value for more than 6 samples. For each tumor type, the correlations between gene (symbol), drug name(need to transform into drug ids), correlation, p-value, sample size, and tumor types are included. Resource data were downloaded from https://www.cancerrxgene.org/gdsc1000/GDSC1000_WebResources/Home.html. please cite the orignal paper if the result is used (Iorio et al., 2016, Cell 166, 740–754. PMID:27397505). 

* BigGIM II - Gene Gene interaction (expression-based) KG:
BigGIM II - Gene Gene interactions (expression-based) is an updated version for BigGIM I with updated datasets from tumor based co-expression or tissue-based gene expression. 
Update from the tumor-based co-expression: With the updated datasets from TCGA pancan study, we used the new version of gene expression value from the ISB-CGC PanCancer Atlas BigQuery Tables (pancancer-atlas.Filtered.EBpp_AdjustPANCAN_IlluminaHiSeq_RNASeqV2_genExp_filtered) to generate the graph (BigGIM II - Gene Gene interaction (expr-expr)). Gene co-expression correlations were computed using Pearson correlation. Gene expressions with observations in at least 25 samples were taken into consideration. Coefficient and p-value were derived from Pearson correlation analysis. 

* BigGIM II - Disease Gene association (Disease-Gene)
It describes which genes are highly frequently mutated in different tumor types using the gene mutation data from TCGA-pancancer.


* _Technical User Guide to TIARA - (instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process)_
* _Modes of Access (provide a link) - Reasoner API v.#.#.#, SmartAPI registry,  KGX - formatted Knowledge Graph_
    * _Link_
    * _Link_
    * _Link_
* _Guide for user on how to open an issue and find current issues to avoid duplicate issues_
* _How to build your own instance for NCATS Deployment pipeline_


**Use Cases**- (Several use cases and detailed curl commands to retrieve the results using the most current Translator standards (eg: TRAPI, biolink, Architecture Principles) (with any that are NOT using these standards marked as such) Please store these use cases in the NCATS Translator Testing Repo and provide a link to the use cases in this wiki page.)
* _Link_
* _Link_

**Knowledge Sources Accessed** - (List the knowledge sources that your tools ingest). See example below.
* _BigGIM and BigCLAM_
* _Columbia Open Health Data_

**Source Code** - (include links to your source code). See example below
* _Jupyter notebook_
* _Code file_

**External Documentation** (List of urls for documentation sites). See example below. 
* _https://www.imdb.com/title/tt0484244/_


