[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

## Integrated Clinical and Environmental Exposures (ICEES+) Exposures Provider

* Patient and participant clinical/survey data + environmental exposures data
* Integrated at patient- and visit-level
* Available for years 2010 - 2019, *with exception for certain use cases*
* Use cases:
  * UNC Health asthma and related common respiratory disorders (UNC Health electronic health record [EHR] data, exposures data)
  * UNC Health - Environmental Polymorphisms Registry (EPR) asthma cohort (UNC Health EHR data, EPR survey data, EPR SNP data, exposures data)
  * Drug-induced liver injury cohort (DILI) (DILI Network survey data, SNP data, UNC Health EHR data and exposures data on subset) *under development*
  * Rare respiratory disorders: primary ciliary dyskenesia, cystic fibrosis, idiopathic bronchiecstasis (UNC PCD registry survey data, UNC Health EHR data, exposures data) *under development*
  * Coronavirus infection (UNC Health EHR data, exposures data)

## Team Contact:
Kara Fecho

# Interfaces

## ICEES+ Open APIs

* [Example queries](https://github.com/NCATS-Tangerine/icees-api/tree/master/#examples)
* API KP: http://icees.renci.org:16340/apidocs [compliant with TRAPI 1.0]
* 2 * N KG API: https://icees.renci.org:16340/apidocs/#/default/post_knowledge_graph
* One-hop KG API: https://icees.renci.org:16340/apidocs#/reasoner/knowledge_graph_one_hop_query_post [compliant with TRAPI 1.0]
* Overlay KG API: https://icees.renci.org:16340/apidocs#/default/knowledge_graph_overlay_knowledge_graph_overlay_post [compliant with TRAPI 1.0]
* API UNC: https://icees.renci.org:16335/apidocs *dummy data for developing SMC algorithm*
* API NIEHS: https://icees.renci.org:16336/apidocs *dummy data for developing SMC algorithm*
* API Duke: https://icees.renci.org:16337/apidocs *dummy data for developing SMC algorithm*
* ICEES+ UI: http://robokop.renci.org:11633

## Subject-predicate-object associations

* Biolink node options (subject or object):
  * biolink:disease
  * biolink:phenotypic_feature
  * biolink:disease_or_phenotypic_feature
  * biolink:chemical_substance
  * biolink:chemical_exposure
  * biolink:drug
  * biolink:activity_and_behavior
  * biolink:environmenal_exposure
  * biolink:sequence_variant

* Biolink predicate options:
  * biolink:correlated_with

## Knowledge Sources

* UNC Health electronic health record system data
* NIEHS EPR participant data
* US Environmental Protection Agency airborne pollutant exposures data
* US Department of Transportation major roadway/highway exposures data
* US Census Bureau American Community Survey socio-economic exposures data
* NC Department of Environmental Quality concentrated animal farming operations (CAFO) exposures data
* NC Department of Environmental Quality landfill exposures data
* National Center for Education Statistics public school exposures data [not yet integrated]

## Source Code

* [![ICEES+ KP Exposure Provider](https://img.shields.io/github/stars/NCATS-Tangerine/icees-api?label=icees-api&style=social)](https://github.com/NCATS-Tangerine/icees-api)
* [ICEES+ UI](http://robokop.renci.org:11633/)
* CAMP FHIR: https://github.com/NCTraCSIDSci/camp-fhir
* FHIR-PIT: https://github.com/NCATS-Tangerine/FHIR-PIT
* Secure Multiparty Computation: https://github.com/RENCI-NRIG/impact-smc
* Machine learning: https://github.com/NCATS-Tangerine/iceesnn
* TranQL: 
  * Web UI: https://tranql.renci.org
  * Sample TranQL queries: https://github.com/NCATS-Tangerine/tranql/blob/master/tranql/queries/ICEES+EPR_sample_query
* CAM/AOP KP: see wiki page [here](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/CAM-KP)

## Deployment

```shell
git clone https://github.com/NCATS-Tangerine/icees-api.git
cd icees-api
# Edit .env
docker-compose up --build
```

# GitHub Repositories, APIs, and other resources:
 
Relevant links can be found [here](https://docs.google.com/document/d/1I___VrabSDFyb1DyRojVM-Hyk5hVkOUY7P3GRoxIFzU/edit?usp=sharing).

Human-readable documentation on ICEES+ can be found [here](https://github.com/NCATS-Tangerine/icees-api/tree/master/docs).

Machine-readable documentation on ICEES+ can be found [here](https://github.com/NCATS-Tangerine/icees-api/tree/master/config).

# External Documentation

Overview: https://researchsoftwareinstitute.github.io/data-translator/

ICEES: https://researchsoftwareinstitute.github.io/data-translator/apps/icees

