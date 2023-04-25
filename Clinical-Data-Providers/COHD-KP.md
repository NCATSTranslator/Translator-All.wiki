[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

# Description

**Columbia Open Health Data (COHD)** is maintained by the Clinical Data Knowledge Provider

- [Columbia Open Health Data (COHD)](http://cohd.io)
  - Clinical associations mined from observational EHR data
  - Conditions, drugs, procedures, gender, race, ethnicity
  - EHR prevalence and co-occurrence count
  - Associations calculated from EHR prevalence and co-occurrence counts
    - Raw co-occurrence counts
    - Chi-squared analysis (p-value)
    - Relative frequency (99% confidence interval)
    - Log-odds ratio (99% confidence interval)
  - Privacy protection measures
- [COHD for COVID-19 Research (COHD-COVID)](http://covid.cohd.io)
  - COHD applied on three cohorts:
    - hospitalized patients with COVID-19
      - stratified by sex and age (18-64 and 65+)
    - hospitalized patients with influenza
    - hospitalized patients

* More details about the COHD dataset can be found in the [Clinical Data Provider prototype Kick-off presentation PDF](https://github.com/NCATSTranslator/NCATSTranslator.github.io/raw/master/presentations/Translator_2020_Kick-Off_Presentation-Clinical_Data_Services.pdf)
* Issues can be consulted and created in the `cohd_api` GitHub repository: https://github.com/WengLab-InformaticsResearch/cohd_api/issues

<!-- How to build your own instance for NCATS Deployment pipeline -->

# Technical User Guide

<!-- instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process) -->

**Mode of Access**

* Columbia Open Health Data

  - Translator Reasoner API v1.0.0 and v0.9.3, registered as a [SmartAPI](http://cohd.smart-api.info/), at [http://cohd.smart-api.info](http://cohd.smart-api.info)
  - Bespoke [OpenAPI](http://cohd.io/api) at [http://cohd.io/api](http://cohd.io/api)

* Columbia Open Health Data for COVID-19 Research

  - Translator Reasoner API v1.0.0 and v0.9.3, registered as a [SmartAPI](http://cohdcovid.smart-api.info/), at [http://cohdcovid.smart-api.info](http://cohdcovid.smart-api.info)
  - Bespoke [OpenAPI](http://covid.cohd.io/api) at [http://covid.cohd.io/api](http://covid.cohd.io/api)

**Use Cases**

<!-- Several use cases and detailed curl commands to retrieve the results using the most current Translator standards (eg: TRAPI, biolink, Architecture Principles) (with any that are NOT using these standards marked as such) Please store these use cases in the NCATS Translator Testing Repo and provide a link to the use cases in this wiki page.) -->

* Notebook Examples:
  - Breast cancer: https://colab.research.google.com/drive/1rMQEqAA6X0T0RfB4DCAEbhMb2uc0LU6g
  - Pain: https://colab.research.google.com/drive/1sd136-RkQ9VUuqDRDlR3qhgJarTO29lU


**Knowledge Sources Accessed**

* [Columbia Open Health Data](http://cohd.io)
* [Columbia Open Health Data for COVID-19 Research](http://covid.cohd.io)

**Source Code**

* COHD API: [https://github.com/WengLab-InformaticsResearch/cohd_api](https://github.com/WengLab-InformaticsResearch/cohd_api)
* COHD-COVID API (branch of COHD API): [https://github.com/WengLab-InformaticsResearch/cohd_api/tree/cohd_covid](https://github.com/WengLab-InformaticsResearch/cohd_api/tree/cohd_covid)

# Additional information

**References**
* Ta CN, Dumontier M, Hripcsak G, Tatonetti NP, Weng C. Columbia Open Health Data, clinical concept prevalence and co-occurrence from electronic health records. Scientific Data. 5:180273; 2018. [doi:10.1038/sdata.2018.273](https://www.nature.com/articles/sdata2018273)
* Lee J, Kim JH, Liu C, Hripcsak G, Natarajan K, Ta CN, Weng C. Columbia Open Health Data for COVID-19 Research: Database Analysis. Journal of Medical Internet Research. 23(9):e31122; 2021. [doi:10.2196/31122](https://www.jmir.org/2021/9/e31122)

**External Documentation**

* https://github.com/WengLab-InformaticsResearch/cohd_api
* https://cohd.io/about.html
* https://research.columbia.edu/covid/devices/openhealth

**Contact**

* Casey Ta