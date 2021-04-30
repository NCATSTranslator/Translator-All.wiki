[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

## ARA Tool Template Overview

See [the Documentation Requirements for Translator Tools from 2021 Program Milestones](https://docs.google.com/document/d/1jGIjN36-LxUyFR0ZtryCsuLe3pr0MR_xJvPr4juvJEw/edit) for more information. 

Below are minimum requirements for documentation of Translator tools and components. Please use the template structure below and create ARA tool pages. If there are additional details that could be provided about the tool please include them in your ARA tool page using the template below. 
Note, each tool must have its own wiki page that is linked to the KP team page. 

Note on shared tools: Tools shared and maintained by multiple teams, please list the teams that support/maintain these tools. e.g. Tool X is provided by Service Provider and Ranking Agent.

Each software component has a standard, permissive software license and is documented in the corresponding GitHub repository. Examples include BSD 3-clause and MIT. APIs, KPs, ARAs, and ARS adhere to the Biolink Model. KPs, ARAs, and ARS adhere to the community ratified APIs and other standards (such as the ReasonerStdAPI), where applicable. APIs, KPs, ARAs, and ARS adhere to a standard of versioning, deprecation, and documentation such that the Translator community understands what has changed and the impact of those changes.

## Template below serves as a guide for ARA tools

[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

**XXX Agent Tool Description** - (include a few sentences describing your tool, a high level explanation of what is this tool used for, link to modes of access which will give the metadata about the resource, and a how-to guide for the tools.) See example below. 

_Sagan - is a XXX Agent tool. Click [here](https://github.com/NCATSTranslator/Translator-All/wiki) to view the XXX Agent team page to view other tools._
_Sagan is a citizen of distant epochs, hearts of the stars gathered by gravity how far away hearts of the stars are creatures of the cosmos and billions upon billions upon billions upon billions upon billions upon billions upon billions._

* Technical User Guide to Sagan - (instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process)
* Guide for user on how to open an issue and find current issues to avoid duplicate issues
* TRAPI link
* Smart API Registry link
* How to build your own instance for NCATS Deployment pipeline

**_Use Cases_** - (Several use cases and detailed curl commands to retrieve the results using the most current Translator standards (eg TRAPI, biolink, 
Architecture Principles,  etc) (with any that are NOT using these standards marked as such) Please store these use cases in the NCATS Translator Testing Repo and provide a link to the use cases in this wiki page.)
* _Link_
* _Link_

**_Knowledge Providers Accessed_**
* sri
* [clinical_risk_ehr](https://github.com/NCATSTranslator/Translator-All/wiki/EHR-Risk-KP)
* [big_gim_ii_drug_response](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Drug-Response-KP)
* [big_gim_ii_tumor_gene_mutation](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Tumor-gene-mutation-KP)
* wellness
* ontology
* [chp](https://github.com/NCATSTranslator/Translator-All/wiki/Connections-Hypothesis-Provider)
* [cam](https://github.com/NCATSTranslator/Translator-All/wiki/CAM-KP)
* [bte](https://github.com/NCATSTranslator/Translator-All/wiki/BioThings-Explorer-(BTE)) ([service provider](https://github.com/NCATSTranslator/Translator-All/wiki/Service-Provider))
* [icees](https://github.com/NCATSTranslator/Translator-All/wiki/ICEES--Exposure-Provider)
* [genepro](https://github.com/NCATSTranslator/Translator-All/wiki/Genetics-Knowledge-Provider)
* [molepro](https://github.com/NCATSTranslator/Translator-All/wiki/Molecular-Data-Provider)
* [cohd](https://github.com/NCATSTranslator/Translator-All/wiki/COHD-KP)
* automat/hetio
* automat/hmdb
* automat/biolink
* automat/pharos
* automat/uberongraph
* automat/chembio
* automat/ontological-hierarchy
* automat/viral-proteome
* automat/intact
* automat/textminingkp
* automat/foodb
* automat/panther
* automat/mychem
* automat/chemical-normalization
* automat/topmed
* automat/hgnc
* automat/cord19-scigraph
* automat/human-goa
* automat/covid-phenotypes
* automat/kegg
* automat/cord19-scibite
* automat/ctd
* automat/gtex
* automat/gtopdb
* automat/robokopkg
* automat/covidkopkg

**_Source Code_**
* GitHub: _https://github.com/ranking-agent/strider_

**_External Documentation_**
* SmartAPI: _http://strider.smart-api.info/_
* Swagger UI: _https://strider.renci.org/docs_
