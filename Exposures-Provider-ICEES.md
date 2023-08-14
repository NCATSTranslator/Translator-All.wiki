[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

## Integrated Clinical and Environmental Exposures Service (ICEES)

## Brief Overview

**High-level description:** ICEES Knowledge Graph (KG) is an open service that exposes clinical data (i.e., electronic health records, clinical study data) that have been integrated at the patient level with public exposures data (e.g., airborne pollutants, major roadways/highways, concentrated animal feeding operations, landfills), with pairwise positive and negative correlations between feature variables reported on edges.

**Example edge interpretation:** ICEES KG shows that cystic fibrosis is correlated with average daily exposure to PM2.5, with a Chi Square statistic of 19.55 and a P value of 0.0006 (N = 1296) in a cohort of patients from UNC Health in year 2010. 

**Data source(s):** ICEES KG exposes data from varied sources, including electronic health record data, clinical study data, and environmental exposures data.

**Key methodologic metrics:** ICEES KG provides pairwise correlations between feature variables, with Chi Square statistic, Chi Square P value, odds ratio, log odds ratios, 95% confidence interval for log odds ratio, Fisher’s exact P value for log odds ratio, and sample size. 

**Regulatory requirement(s) and/or licensing restriction(s):** Service is compliant with all federal and institutional regulations.

## Detailed Description

ICEES provides a regulatory-compliant, open framework and approach for exposing and exploring sensitive patient data (e.g., electronic health records, clinical research data, survey data) that have been integrated with a variety of public environmental exposures data (e.g., airborne pollutants, major roadways/highways, landfills, concentrated animal farming operations, socio-environmental indicators). The design of ICEES is use-case driven, which means that different ICEES endpoints provision data on different cohorts and data elements, albeit with overlap in certain cases.

ICEES is accessible through two general services: (1) **ICEES+** is fully featured and supports functionalities such as dynamic cohort creation and exploratory bivariate and multivariate analysis; and (2) **ICEES KG** is static and supports knowledge graph queries over a pre-computed correlational matrix that provides pairwise comparisons between feature variables. Both ICEES+ and ICEES KG support multiple use cases. Users of bother services are provided with a total sample size and statistical metrics on precomputed correlations: Chi Square statistic, degrees of freedom, and _P_ value; Fisher's Exact odds ratio, Fisher's Exact _P_ value, log odds ratio, and 95% confidence interval for the log odds ratio. Note that ICEES KG cohorts are described in edge attributes by file name. For example, cohort "PCD_UNC_patient_2014_v6_binned_deidentified|pcd|v6|2023_02_06_16_21_25" describes a cohort focused on primary ciliary dyskinesia from patients at UNC Health in year 2014; the remainder of the file name indicates that the data are binned and deidentified, indicating full regulatory and institutional compliance, and derived from a v6 dataset generated in 2023. 

**Example Observations** The ICEES KG shows that asthma is positively correlated with fexofenadine, with a log odds ratio of 2.15 (95% confidence interval: [1.99, 2.32]; N=157,412) in a cohort of patients from UNC Health in year 2014. ICEES KG shows that cystic fibrosis is correlated with average daily exposure to PM2.5, with a Chi Square statistic of 19.55 and a P value of 0.0006 (N = 1296) in a cohort of patients from UNC Health in year 2010. ICEES KG shows that cystic fibrosis is positively correlated with cetirizine, with a log odds ratio of 1.96 (95% confidence interval: [1.54, 2.37]; N = 5688) in a cohort of patients from UNC Health in year 2016.

## Select References

Fecho K, Pfaff E, Xu H, Champion J, Cox S, Stillwell L, Bizon C, Peden D, Krishnamurthy A, Tropsha A, Ahalt SC. A novel approach for exposing and sharing clinical data: the Translator Integrated Clinical and Environmental Exposures Service. J Am Med Inform Assoc 2019;26(10):1064–1073. doi: 10.1093/jamia/ocz042. 

Fecho K,* Haaland P, Krishnamurthy A, Lan B, Ramsey S, Schmitt PL, Sharma P, Sinha M, Xu H. An approach for open multivariate analysis of integrated clinical and environmental exposures data. Inform Med Unlocked 2021;26:100733. doi.org/10.1016/j.imu.2021.100733. *Apart from first/lead author, all other authors are listed in alphabetical order.

# External Documentation

[ICEES+](https://researchsoftwareinstitute.github.io/data-translator/apps/icees)

  *The link above takes users to a web page that includes a user manual; however, please note that the page is hosted on a site that may contain outdated information on other pages.

## Use Cases

  * Asthma and related common respiratory disorders
  * Primary ciliary dyskinesia and related rare respiratory disorders
  * Drug-induced liver injury
  * Coronavirus infection

## Supporting Data Sources

* [UNC Health Carolina Data Warehouse for Health data](https://tracs.unc.edu/index.php/services/informatics-and-data-science/cdw-h)
* [NIEHS Personalized Environment and Genes Study (PEGS) participant data (formerly known as Environmental Polymorphisms Registry](https://www.niehs.nih.gov/research/clinical/studies/pegs/index.cfm)
* [DILI Network participant data](https://repository.niddk.nih.gov/studies/dilin/)
* [US Environmental Protection Agency airborne pollutant exposures data](https://www.epa.gov/hesc/rsig-related-downloadable-data-files)
* [US Department of Transportation, Federal Highway Administration, Highway Performance Monitoring System major roadway/highway exposures data](http://www.fhwa.dot.gov/policyinformation/travel_monitoring/pubs/aadt/)
* [US Census Bureau TIGER/line roadway data](http://www.census.gov/geo/maps-data/data/tiger-line.html)
* [US Census Bureau American Community Survey socio-economic exposures data](https://www.census.gov/programs-surveys/acs/data.html)
* [NC Department of Environmental Quality concentrated animal feeding operations (CAFO) exposures data](https://deq.nc.gov/cafo-map)
* [NC Department of Environmental Quality landfill exposures data](https://www.nconemap.gov/datasets/ncdenr::active-permitted-landfills/about)
* [National Center for Education Statistics public school exposures data](https://nces.ed.gov/datatools/) [not yet integrated]

## Terms and Conditions of Use

* ICEES+ and ICEES KG terms and conditions of use can be accessed [here](https://github.com/NCATSTranslator/Translator-All/wiki/Exposures-Provider-ICEES-and-ICEES-KG-Terms-and-Conditions-of-Use).

## GitHub Repositories and Technical User Guides

* [ICEES+ API Code GitHub repository](https://github.com/ExposuresProvider/icees-api/tree/master/)
* [ICEES+ API Configuration Files GitHub repository](https://github.com/ExposuresProvider/icees-api-config)
* [ICEES+ API deployment information](https://github.com/ExposuresProvider/icees-api/tree/master/#readme)
* [ICEES+ QC tool deployment information](https://github.com/ExposuresProvider/icees-api/blob/master/README.md#how-to-run-qc-tool) *also see information posted below*
* [ICEES+ example queries](https://github.com/NCATS-Tangerine/icees-api/tree/master/#examples)
* [ICEES KG GitHub repository](https://github.com/ExposuresProvider/icees-kg)
* [ICEES KG Jupyter notebook with example asthma KG query and output](https://colab.research.google.com/drive/1ShaVyV3fAgLwCki3Zgjl9ewAOUEloFhm?usp=sharing)
* [ICEES KG Jupyter notebook with example DILI KG query and output](https://colab.research.google.com/drive/1Rinc7h61ykJlWNt_1nfHnm5-tegLZt7T?usp=sharing)
* [CAMP FHIR](https://github.com/NCTraCSIDSci/camp-fhir)
* [FHIR-PIT](https://github.com/NCATS-Tangerine/FHIR-PIT)
* [Secure Multiparty Computation](https://github.com/RENCI-NRIG/impact-smc)
* TranQL: [Web UI](https://tranql.renci.org), [Example TranQL queries](https://github.com/NCATS-Tangerine/tranql/blob/master/tranql/queries/ICEES+EPR_sample_query)

## Modes of Access

*TRAPI 1.3.0 endpoints:*

* [ICEES KG](https://automat.transltr.io/#/icees-kg/reasoner_api_1_2_query_post)

*ICEES+ OpenAPI endpoints:*

* [ICEES+ Asthma API - development](https://icees-asthma-dev.apps.renci.org/apidocs) ([PermaLink](https://perma.cc/296U-FU2U))
* [ICEES+ Asthma API - production](https://icees-asthma.renci.org/apidocs) ([PermaLink](https://perma.cc/7RWE-78JL))
* [ICEES+ DILI API - development](https://icees-dili-dev.apps.renci.org/apidocs) ([PermaLink](https://perma.cc/W38Y-ETZ6))
* [ICEES+ DILI API - production](https://icees-dili.renci.org/apidocs) ([PermaLink](https://perma.cc/Q5S4-XW5U))
* [ICEES+ PCD API - development](https://icees-pcd-dev.apps.renci.org/apidocs) ([PermaLink](https://perma.cc/N3YE-975T))
* [ICEES+ PCD API - production](https://icees-pcd.renci.org/apidocs) ([PermaLink](https://perma.cc/9MBG-PAY7))

*ICEES+ SMC OpenAPI endpoints:*

* [ICEES+ UNC SMC API](https://icees.renci.org:16335/apidocs) *dummy data for developing SMC algorithm (port not active)*
* [ICEES+ NIEHS SMC API](https://icees.renci.org:16336/apidocs) *dummy data for developing SMC algorithm (port not active)*
* [ICEES+ Duke SMC API](https://icees.renci.org:16337/apidocs) *dummy data for developing SMC algorithm (port not active)*

*Environmental Exposures OpenAPIs*

* [Airborne Pollutant Exposures Service](https://bdt-social.renci.org/socio_environmental_exposures_api/v1/ui/); [GitHub repo](https://github.com/lstillwe/cmaq-exposures-api)
* [Roadway/Highway Exposures Service](https://bdt-cmaq.renci.org/cmaq_exposures_api/v1/ui/); [GitHub repo](https://github.com/lstillwe/roadway-proximity-api)
* [Socio-economic Exposures Service](https://bdt-proximity.renci.org/roadway_proximity_api/v1/ui/); [GitHub repo](https://github.com/lstillwe/socio-economic-api)

*SmartAPI registrations:*

* [ICEES+ asthma - production](https://smart-api.info/registry?q=bb806f5c81e86fe12660fa307d4b0a97)
* [ICEES+ DILI - production](https://smart-api.info/registry?q=749c8f527fa07964de692e0969b71a4e)
* [ICEES+ PCD - production](https://smart-api.info/registry?q=4153c947a32e2e2a55a320d0bee22077)
* [ICEES KG - TRAPI 1.3.0](http://smart-api.info/registry?q=f07adfc2bf90b70a12d74c018f1acec6)
* [ICEES KG - ITRB production](http://smart-api.info/registry?q=2f2809cd56f9568529e6fc803c3ae788)
* [ICEES KG - ITRB test](http://smart-api.info/registry?q=ec9bffd2d59c7fb21e9472d81a842054)
* [ICEES KG - ITRB staging](http://smart-api.info/registry?q=a617a6867b9b9ccffe9361cf095519bf)
* [Airborne Pollutant Exposures SmartAPI](http://smart-api.info/registry?q=airborne&tags=translator)
* [Roadway Exposures SmartAPI](http://smart-api.info/registry?q=exposures&tags=translator)
* [Socio-environmental Exposures SmartAPI](http://smart-api.info/registry?q=socio&tags=translator)

## Issues should be posted in the [ICEES+ GitHub repository](https://github.com/NCATS-Tangerine/icees-api/issues) or the [ICEES KG GitHub repository](https://github.com/ExposuresProvider/icees-kg/issues).

## ICEES KG Biolink subject-predicate-object associations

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
  * biolink:positively_correlated_with
  * biolink:negatively_correlated_with

# CAM/AOP KP

Exposures Provider also supports the CAM (Causal Activity Model)/AOP (Adverse Outcome Pathway) Knowledge Provider (KP). See wiki page [here](https://github.com/NCATSTranslator/Translator-All/wiki/Exposures-Provider-CAM-AOP).

