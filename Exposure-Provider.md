ICEES+ KP Exposure Provider
* Patient data + environmental exposures data
* Integrated at patient- and visit-level
* UNC Health Care System (UNCHCS) + NIEHS Environmental Polymorphisms Registry (EPR)
* Observational EHR data, EPR survey data, SNP data, exposures data 
* Available for years 2010 – 2016

[![ICEES+ KP Exposure Provider](https://img.shields.io/github/stars/NCATS-Tangerine/icees-api?label=icees-api&style=social)](https://github.com/NCATS-Tangerine/icees-api)

##### Access

* ICEES+ Open APIs
  * API KP: http://icees.renci.org:16339/apidocs
  * API UNC: https://icees.renci.org:16335/apidocs
  * API NIEHS: https://icees.renci.org:16336/apidocs
  * API Duke: https://icees.renci.org:16337/apidocs
  * Prototype ICEES+ Wireframe UI: http://robokop.renci.org:3001
* TranQL: 
  * Web UI: https://tranql.renci.org
  * [Sample TranQL queries](https://github.com/NCATS-Tangerine/tranql/blob/master/tranql/queries/ICEES+EPR_sample_query)
* Components
  * FHIR-PIT: https://github.com/NCATS-Tangerine/FHIR-PIT
  * Secure Multiparty Computation: https://github.com/RENCI-NRIG/impact-smc
  * Machine learning: https://github.com/NCATS-Tangerine/iceesnn

##### Deploy

```shell
git clone https://github.com/NCATS-Tangerine/icees-api.git
cd icees-api
# Edit .env
docker-compose up --build
```
