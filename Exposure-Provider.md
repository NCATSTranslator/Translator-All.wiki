[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

## Integrated Clinical and Environmental Exposures (ICEES+) Exposures Provider

* Patient data + environmental exposures data (airborne pollutant exposures, major roadway/highway exposures, socio-economic exposures, CAFO exposures, landfill exposures)
* Integrated at patient- and visit-level
* Available for years 2010 - 2019
* Use cases:
  * UNC Health asthma and related common respiratory disorders (UNC Health EHR data, exposures data)
  * UNC Health - Environmental Polymorphisms Registry (EPR) asthma cohort (UNC Health EHR data, EPR survey data, SNP data, exposures data)
  * Drug-induced liver injury cohort (DILI) (DILI Network survey data, SNP data, UNC Health EHR data and exposures data on subset) [under development]
  * Rare respiratory disorders: primary ciliary dyskenesia, cystic fibrosis, idiopathic bronchiecstasis (UNC PCD registry survey data, UNC Health EHR data, exposures data) [under development]
  * COVID-19 (UNC Health EHR data, exposures data)

## Team Contact:
Kara Fecho

# Interfaces

## ICEES+ Open APIs

* API KP: http://icees.renci.org:16340/apidocs
* 2 * N KG API: https://icees.renci.org:16340/apidocs/#/default/post_knowledge_graph
* One-hop KG API: https://icees.renci.org:16340/apidocs/#/default/post_knowledge_graph_one_hop 
* Overlay KG API: https://icees.renci.org:16340/apidocs/#/default/post_knowledge_graph_overlay
* API UNC: https://icees.renci.org:16335/apidocs (dummy data for developing SMC algorithm)
* API NIEHS: https://icees.renci.org:16336/apidocs (dummy data for developing SMC algorithm)
* API Duke: https://icees.renci.org:16337/apidocs (dummy data for developing SMC algorithm)
* Prototype ICEES+ Wireframe UI: http://robokop.renci.org:3001

## Knowledge Sources

See description above.

## Source Code

* [![ICEES+ KP Exposure Provider](https://img.shields.io/github/stars/NCATS-Tangerine/icees-api?label=icees-api&style=social)](https://github.com/NCATS-Tangerine/icees-api)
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

https://researchsoftwareinstitute.github.io/data-translator/

