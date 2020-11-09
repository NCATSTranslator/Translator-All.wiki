[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

## Integrated Clinical and Environmental Exposures (ICEES+) Exposures Provider

* Patient data + environmental exposures data (airborne pollutant exposure, major roadway/highway exposure, socio-economic exposures, CAFO exposure)
* Integrated at patient- and visit-level
* UNC Health Care System (UNCHCS) + NIEHS Environmental Polymorphisms Registry (EPR) - use case focus is asthma and related respiratory conditions; additional use cases under development include drug-induced livery injury, primary ciliary dyskenesia, COVID-19
* Observational EHR data, EPR survey data, SNP data, exposures data 
* Available for years 2010 – 2016 (years 2017 - 2019 will be available in November 2020)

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

# Knowledge Sources

See description above.

# Source Code

* [![ICEES+ KP Exposure Provider](https://img.shields.io/github/stars/NCATS-Tangerine/icees-api?label=icees-api&style=social)](https://github.com/NCATS-Tangerine/icees-api)
* CAMP FHIR: https://github.com/NCTraCSIDSci/camp-fhir
* FHIR-PIT: https://github.com/NCATS-Tangerine/FHIR-PIT
* Secure Multiparty Computation: https://github.com/RENCI-NRIG/impact-smc
* Machine learning: https://github.com/NCATS-Tangerine/iceesnn
* TranQL: 
  * Web UI: https://tranql.renci.org
  * Sample TranQL queries: https://github.com/NCATS-Tangerine/tranql/blob/master/tranql/queries/ICEES+EPR_sample_query
* CAM/AOP KP: under development

## Deployment

```shell
git clone https://github.com/NCATS-Tangerine/icees-api.git
cd icees-api
# Edit .env
docker-compose up --build
```

# External Documentation

https://researchsoftwareinstitute.github.io/data-translator/
