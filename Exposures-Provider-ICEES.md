[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

## Integrated Clinical and Environmental Exposures Service (ICEES+)

ICEES+ provides a regulatory-compliant, open framework and approach for exposing and exploring sensitive patient data (e.g., electronic health records, survey data) that have been integrated with a variety of public environmental exposures data (e.g., airborne pollutants, major roadways/highways, landfills, concentrated animal farming operations, socio-environmental indicators). The design of ICEES+ is use-case driven, which means that different ICEES+ endpoints provision data on different cohorts and data elements, albeit with overlap in certain cases.

## Use Cases

  * Asthma and related common respiratory disorders
  * Primary ciliary dyskinesia and related rare respiratory disorders
  * Drug-induced liver injury
  * Coronavirus infection

# Terms and Conditions of Use

* [ICEES terms and conditions of use]()

# Technical User Guide

* [ICEES+ Jupyter notebook with example asthma KG query and output](https://colab.research.google.com/drive/1ShaVyV3fAgLwCki3Zgjl9ewAOUEloFhm?usp=sharing)
* [ICEES+ Jupyter notebook with example DILI KG query and output](https://colab.research.google.com/drive/1Rinc7h61ykJlWNt_1nfHnm5-tegLZt7T?usp=sharing)
* [ICEES+ example queries for all query endpoints](https://github.com/NCATS-Tangerine/icees-api/tree/master/#examples)
* [ICEES+ API Code GitHub repository](https://github.com/NCATS-Tangerine/icees-api/tree/master/)
* [ICEES+ API Configuration Files GitHub repository](https://github.com/NCATS-Tangerine/icees-api-config)
* [ICEES+ API deployment information](https://github.com/NCATS-Tangerine/icees-api/tree/master/#readme)
* [ICEES+ QC tool deployment information](https://github.com/NCATS-Tangerine/icees-api/blob/master/README.md#how-to-run-qc-tool) *also see information posted below*

## Modes of Access

*TRAPI 1.2.0 API endpoints:*

* [ICEES+ Asthma API - development](https://icees-asthma-dev.apps.renci.org/apidocs)
* [ICEES+ Asthma API - production](https://icees-asthma.renci.org/apidocs)
* [ICEES+ DILI API - development](https://icees-dili-dev.apps.renci.org/apidocs)
* [ICEES+ DILI API - production](https://icees-dili.renci.org/apidocs)
* [ICEES+ PCD API - development](https://icees-pcd-dev.apps.renci.org/apidocs)
* [ICEES+ PCD API - production](https://icees-pcd.renci.org/apidocs )

*TRAPI 1.0.0 API endpoints:*

* [ICEES+ UNC SMC API](https://icees.renci.org:16335/apidocs) *dummy data for developing SMC algorithm (port not active)*
* [ICEES+ NIEHS SMC API](https://icees.renci.org:16336/apidocs) *dummy data for developing SMC algorithm (port not active)*
* [ICEES+ Duke SMC API](https://icees.renci.org:16337/apidocs) *dummy data for developing SMC algorithm (port not active)*

*SmartAPI TRAPI 1.2.0 registrations:*

* [ICEES+ SmartAPI - asthma development](https://smart-api.info/registry?q=75217ab1d84ecc501a8b7f6c96506ec0)
* [ICEES+ SmartAPI - asthma production](https://smart-api.info/registry?q=bb806f5c81e86fe12660fa307d4b0a97)
* [ICEES+ SmartAPI - DILI development](https://smart-api.info/registry?q=885dca2e86911d6dc07d749078a77a83)
* [ICEES+ SmartAPI - DILI production](https://smart-api.info/registry?q=749c8f527fa07964de692e0969b71a4e)
* [ICEES+ SmartAPI - PCD development](https://smart-api.info/registry?q=229d89b6896b5c272e22d735eebe7e24)
* [ICEES+ SmartAPI - PCD production](https://smart-api.info/registry?q=4153c947a32e2e2a55a320d0bee22077)

*SmartAPI TRAPI 1.0.0 registrations:*

* [Airborne Pollutant Exposures SmartAPI](http://smart-api.info/registry?q=airborne&tags=translator)
* [Roadway Exposures SmartAPI](http://smart-api.info/registry?q=exposures&tags=translator)
* [Socio-environmental Exposures SmartAPI](http://smart-api.info/registry?q=socio&tags=translator)

## Issues should be posted in the [ICEES API GitHub repository](https://github.com/NCATS-Tangerine/icees-api/issues)

## Subject-predicate-object associations

* Biolink node options (subject or object):
  * biolink:Disease
  * biolink:PhenotypicFeature
  * biolink:DiseaseOrPhenotypicFeature
  * biolink:ChemicalEntity
  * biolink:ChemicalExposure
  * biolink:Drug
  * biolink:SmallMolecule
  * biolink:ActivityAndBehavior
  * biolink:Environment
  * biolink:EnvironmentalExposure
  * biolink:SequenceVariant
  * biolink:ClinicalIntervention

* Biolink predicate options:
  * biolink:correlated_with
  * biolink:has_real_world_evidence_of_association_with

## Knowledge Sources Accessed

* UNC Health electronic health record system data
* NIEHS EPR participant data
* DILI Network participant data
* [US Environmental Protection Agency airborne pollutant exposures data](https://www.epa.gov/hesc/rsig-related-downloadable-data-files)
* [US Department of Transportation, Federal Highway Administration, Highway Performance Monitoring System major roadway/highway exposures data](http://www.fhwa.dot.gov/policyinformation/travel_monitoring/pubs/aadt/)
* [US Census Bureau TIGER/line roadway data](http://www.census.gov/geo/maps-data/data/tiger-line.html)
* [US Census Bureau American Community Survey socio-economic exposures data](https://www.census.gov/programs-surveys/acs/data.html)
* [NC Department of Environmental Quality concentrated animal farming operations (CAFO) exposures data](https://deq.nc.gov/cafo-map)
* [NC Department of Environmental Quality landfill exposures data](https://www.nconemap.gov/datasets/ncdenr::active-permitted-landfills/about)
* [National Center for Education Statistics public school exposures data](https://nces.ed.gov/datatools/) [not yet integrated]

## Source Code

* [ICEES+ API](https://github.com/NCATS-Tangerine/icees-api)
* [ICEES+ API configuration files](https://github.com/NCATS-Tangerine/icees-api-config)
* [CAMP FHIR](https://github.com/NCTraCSIDSci/camp-fhir)
* [FHIR-PIT](https://github.com/NCATS-Tangerine/FHIR-PIT)
* [Secure Multiparty Computation](https://github.com/RENCI-NRIG/impact-smc)
* TranQL: 
  * [Web UI](https://tranql.renci.org)
  * [Example TranQL queries](https://github.com/NCATS-Tangerine/tranql/blob/master/tranql/queries/ICEES+EPR_sample_query)

## Deployment

```shell
git clone https://github.com/NCATS-Tangerine/icees-api.git
cd icees-api
# Edit .env
docker-compose up --build
```
# CAM/AOP KP

See wiki page [here](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/CAM-KP)

# External Documentation

[Overview](https://researchsoftwareinstitute.github.io/data-translator/)

[ICEES+](https://researchsoftwareinstitute.github.io/data-translator/apps/icees)

