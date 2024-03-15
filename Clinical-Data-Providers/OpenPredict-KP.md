**Homepage Link**: 

**Description**: The OpenPredict API can be queried for a pre-computed set of drug-disease pair predictions (e.g., potential drugs treating a given disease or the potential diseases a given drug could treat) or similarity scores (e.g., drugs similar to a given drug or diseases similar to a given disease) from graphs embeddings.

Get predicted targets for a given entity.  The potential drugs treating a given disease, or the potential diseases a given drug could treat. 
Use the `/predict` operation to easily retrieve predictions for a given entity. (operation annotated for the [BioThings Explorer](https://x-bte-extension.readthedocs.io/en/latest/x-bte-kgs-operations.html)). 
Predictions are currently produced using the [PREDICT method](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3159979/) from the [fair-workflows/openpredict](https://github.com/fair-workflows/openpredict) project.  You can also install the [OpenPredict Python package] (https://pypi.org/project/openpredict/) to train and serve a new model yourself. More documentation available at https://github.com/MaastrichtU-IDS/translator-openpredict/actions/workflows/run-tests-prod.yml. Service supported by the [NCATS Translator project](https://ncats.nih.gov/translator/about)

**Data sources**
The current model includes embeddings from:
  - DrugBank-OMIM [Predict reference dataset](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3159979/)
  - The [NeuroDKG](https://github.com/MaastrichtU-IDS/neuro_dkg), a curated database of neurological diseases and the drugs that can be used to treat them
  - Embeddings generated from clinical co-occurrence counts from [COHD](https://github.com/NCATSTranslator/Translator-All/wiki/COHD-KP)

New embeddings can be easily added in `JSON` format via the [OpenPredict API ](https://openpredict.semanticscience.org/)

Work in progress:
  - Integrate other KPs data
  - Curated drug indication dataset from DailyMed.
  - A curated database of repositioned drugs used off-label curated from the literature

**Key metrics**
- Prediction score from machine learning model (range: [0-1])
- Embedding similarity score (range: [0-1])

**Technical User Guide**

**[The OpenPredict API](https://openpredict.semanticscience.org/)** is maintained by the Clinical Data Knowledge Provider

<!-- instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process) -->

**Modes of Access**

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

**Additional Links**:

* The testing process is described at https://github.com/MaastrichtU-IDS/translator-openpredict/blob/master/TESTING.md
* Documentation to contribute: https://github.com/MaastrichtU-IDS/translator-openpredict/blob/master/CONTRIBUTING.md
* GitHub: https://github.com/fair-workflows/openpredict
**Contact**

* Vincent Emonet
