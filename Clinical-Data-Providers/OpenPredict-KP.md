[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

**[The OpenPredict API](https://openpredict.semanticscience.org/)** is maintained by the Clinical Data Knowledge Provider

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

* Issues can be consulted and created in the `translator-openpredict` GitHub repository: https://github.com/MaastrichtU-IDS/translator-openpredict/issues
* You can easily deploy your own instance using the Docker image and `docker-compose.yml` provided, instructions can be found in the [README.md](https://github.com/MaastrichtU-IDS/translator-openpredict).

**Technical User Guide**

<!-- instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process) -->

* 

**Mode of Access**

* Translator Reasoner API v1.0.0-beta, registered as a [SmartAPI](https://smart-api.info/ui/89054eff6ee6d91641d278d9ffdb3993)
  * Bespoke [OpenAPI](https://api.collaboratory.semanticscience.org) at [https://openpredict.semanticscience.org](https://api.collaboratory.semanticscience.org)

**Use Cases**

<!-- Several use cases and detailed curl commands to retrieve the results using the most current Translator standards (eg: TRAPI, biolink, Architecture Principles) (with any that are NOT using these standards marked as such) Please store these use cases in the NCATS Translator Testing Repo and provide a link to the use cases in this wiki page.) -->

* Notebook examples: https://github.com/MaastrichtU-IDS/translator-openpredict/blob/master/docs/openpredict-examples.ipynb

**Knowledge Sources Accessed**

* OMIM
* DrugBank
* COHD

**Source Code**

* OpenPredict API: [https://github.com/MaastrichtU-IDS/translator-openpredict](https://github.com/MaastrichtU-IDS/translator-openpredict)

**External Documentation**

* The testing process is described at https://github.com/MaastrichtU-IDS/translator-openpredict/blob/master/TESTING.md
* Documentation to contribute: https://github.com/MaastrichtU-IDS/translator-openpredict/blob/master/CONTRIBUTING.md

**Contact**

* Vincent Emonet
