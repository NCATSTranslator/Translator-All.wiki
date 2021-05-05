[back to home](https://github.com/NCATSTranslator/Translator-All/wiki)

[definitions](https://docs.google.com/spreadsheets/d/1C8hKXacxtQC5UzXI4opQs1r4pBJ_5hqgXrZH_raYQ4w/edit#gid=1581951609)

## About

Strider is an ARA that implements the [Translator Reasoner API (TRAPI)](https://github.com/NCATSTranslator/ReasonerAPI#readme). It is the KP-querying, result-assembling module of ARAGORN. Strider is developed by the Ranking Agent team.

* Documentation about running and deploying Strider is on [GitHub](https://github.com/ranking-agent/strider)
* To contribute to Strider, see the [guidelines](https://github.com/ranking-agent/strider/).
* To experiment with Strider, see the [Swagger UI](https://strider.renci.org/docs) or [SmartAPI](https://strider.smart-api.info)

## Using Strider

Clients should POST a request with body type application/json in the TRAPI Request format. When a query graph is provided, Strider will consult KPs to fill in the knowledge graph and construct (complete) results. It will return a TRAPI Response.

### Knowledge providers accessed

* sri
* [clinical_risk_ehr](https://github.com/NCATSTranslator/Translator-All/wiki/EHR-Risk-KP)
* [big_gim_ii_drug_response](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Drug-Response-KP)
* [big_gim_ii_tumor_gene_mutation](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Tumor-gene-mutation-KP)
* [wellness](https://github.com/NCATSTranslator/Translator-All/wiki/Wellness-KP)
* ontology
* [chp](https://github.com/NCATSTranslator/Translator-All/wiki/Connections-Hypothesis-Provider)
* [cam](https://github.com/NCATSTranslator/Translator-All/wiki/CAM-KP)
* [bte](https://github.com/NCATSTranslator/Translator-All/wiki/BioThings-Explorer-(BTE)) ([service provider](https://github.com/NCATSTranslator/Translator-All/wiki/Service-Provider))
* [icees](https://github.com/NCATSTranslator/Translator-All/wiki/ICEES--Exposure-Provider)
* [genepro](https://github.com/NCATSTranslator/Translator-All/wiki/Genetics-Knowledge-Provider)
* [molepro](https://github.com/NCATSTranslator/Translator-All/wiki/Molecular-Data-Provider)
* [cohd](https://github.com/NCATSTranslator/Translator-All/wiki/COHD-KP)
* [automat](https://github.com/NCATSTranslator/Translator-All/wiki/Automat)
  * hetio
  * hmdb
  * biolink
  * pharos
  * uberongraph
  * chembio
  * ontological-hierarchy
  * viral-proteome
  * intact
  * textminingkp
  * foodb
  * panther
  * mychem
  * chemical-normalization
  * topmed
  * hgnc
  * cord19-scigraph
  * human-goa
  * covid-phenotypes
  * kegg
  * cord19-scibite
  * ctd
  * gtex
  * gtopdb
  * robokopkg
  * covidkopkg

## Source Code
* [GitHub](https://github.com/ranking-agent/strider)

## External Documentation
* [SmartAPI](http://strider.smart-api.info/)
* [Swagger UI](https://strider.renci.org/docs)
