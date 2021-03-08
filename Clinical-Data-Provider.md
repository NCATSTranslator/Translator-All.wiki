[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

The Clinical Data KP provides Clinical data from various sources:

- [Columbia Open Health Data (COHD)](http://cohd.io)
  - Clinical associations mined from observational EHR data
  - Conditions, drugs, procedures, gender, race, ethnicity
  - EHR prevalence and Co-occurrence count
  - Associations calculated from EHR prevalence and co-occurrence count
  - Privacy protection measures
- [COHD for COVID-19 Research (COHD-COVID)](http://covid.cohd.io)
  - COHD applied on three cohorts:
    - hospitalized patients with COVID-19
      - stratified by sex and age (18-64 and 65+)
    - hospitalized patients with influenza
    - hospitalized patients
- [OpenPredict](https://openpredict.semanticscience.org/)
  - The OpenPredict API can be queried for a pre-computed set of drug-disease pair predictions
 predictions from graphs embeddings
  - The current model include embeddings from:
    - DrugBank-OMIM [Predict reference dataset](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3159979/)
    - The [NeuroDKG](https://github.com/MaastrichtU-IDS/neuro_dkg), a curated database of neurological diseases and the drugs that can be used to treat them
  - New embeddings can be easily added in `JSON` format via the [OpenPredict API ](https://openpredict.semanticscience.org/)
  - Work in progress:
    - Integrate COHD embeddings, and other KPs data
    - Curated drug indication dataset from DailyMed.
    - A curated database of repositioned drugs used off-label curated from the literature
- [The Knowledge Collaboratory](https://api.collaboratory.semanticscience.org/)
  - A web UI, the [Nanobench](https://github.com/vemonet/nanobench), to publish Translator-compliant claims to the [Nanopublication network](http://nanopub.org/wordpress/), such as drug indications with their medical context.
  - A [Translator Reasoner API](https://api.collaboratory.semanticscience.org/) `v1.0.0` to query the published claimed, and available `KGX` dumps.
  - Currently includes data signed and published in the Nanopublications network:
    - Drug actions with their medical context
    - Drug-disease associations claims

> See the [Clinical Data Provider prototype Kick-off presentation PDF](https://github.com/NCATSTranslator/NCATSTranslator.github.io/raw/master/presentations/Translator_2020_Kick-Off_Presentation-Clinical_Data_Services.pdf).

## Team Contact:

* Casey Ta (Columbia Open Health Data)

* Vincent Emonet (OpenPredict and Knowledge Collaboratory)

# Modes of Access

### Columbia Open Health Data

- Translator Reasoner API v1.0.0 and v0.9.3, registered as a [SmartAPI](http://cohd.smart-api.info/), at [http://cohd.smart-api.info](http://cohd.smart-api.info)
- Bespoke [OpenAPI](http://cohd.io/api) at [http://cohd.io/api](http://cohd.io/api)

### Columbia Open Health Data for COVID-19 Research

- Translator Reasoner API v1.0.0 and v0.9.3, registered as a [SmartAPI](http://cohdcovid.smart-api.info/), at [http://cohdcovid.smart-api.info](http://cohdcovid.smart-api.info)
- Bespoke [OpenAPI](http://covid.cohd.io/api) at [http://covid.cohd.io/api](http://covid.cohd.io/api)

### OpenPredict

* Translator Reasoner API v1.0.0-beta, registered as a [SmartAPI](https://smart-api.info/ui/e9f69b81e755e163fdf6c41a2b5e07c0)
* Bespoke [OpenAPI](https://openpredict.semanticscience.org) at [https://openpredict.semanticscience.org](https://openpredict.semanticscience.org)

### Knowledge Collaboratory

* Translator Reasoner API v1.0.0-beta, registered as a [SmartAPI](https://smart-api.info/ui/89054eff6ee6d91641d278d9ffdb3993)
* Bespoke [OpenAPI](https://api.collaboratory.semanticscience.org) at [https://api.collaboratory.semanticscience.org](https://api.collaboratory.semanticscience.org)
* Retrieve the Knowledge Collaboratory as files in the KGX format using the [`/kgx`](http://api.collaboratory.semanticscience.org/kgx) call (in development)

# Knowledge Sources Accessed

- [Columbia Open Health Data](http://cohd.io)
- [Columbia Open Health Data for COVID-19 Research](http://covid.cohd.io)
- [SRI Name Resolution API](https://name-resolution-sri.renci.org/docs) to suggests relevant identifiers when a user publish a claim using the Knowledge Collaboratory web UI.
- The [Nanopublications network](http://nanopub.org/wordpress/) to store claims for the Knowledge Collaboratory

## Source Code

- COHD API: [https://github.com/WengLab-InformaticsResearch/cohd_api](https://github.com/WengLab-InformaticsResearch/cohd_api)
- COHD-COVID API (branch of COHD API): [https://github.com/WengLab-InformaticsResearch/cohd_api/tree/cohd_covid](https://github.com/WengLab-InformaticsResearch/cohd_api/tree/cohd_covid)
- OpenPredict API: [https://github.com/MaastrichtU-IDS/translator-openpredict](https://github.com/MaastrichtU-IDS/translator-openpredict)
- Knowledge Collaboratory API: [https://github.com/MaastrichtU-IDS/knowledge-collaboratory-api](https://github.com/MaastrichtU-IDS/knowledge-collaboratory-api)

## External Documentation

Refer to the OpenAPI documentation for each API, and to their respective `README.md` to run the APIs locally.