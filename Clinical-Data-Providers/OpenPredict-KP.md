**Homepage Link**: 

**Description**: OpenPredict is a machine learning model to predict drug-treats-disease relations. Predictions are based on a similarity-based machine learning approach called [PREDICT](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3159979/), which is implemented in the open-source [fair-workflows/openpredict](https://github.com/fair-workflows/openpredict) project.

The OpenPredict API can be used to find drugs to treat a given disease and also retrieve the most similar drugs/diseases. 
 - Use the `/query` operation to submit a [TRAPI](https://github.com/NCATSTranslator/ReasonerAPI) query to the service. The `score` represents the probability of the drug-disease relation to be in the `treats` class (range: [0-1])
 - Use the `/predict` operation to retrieve predictions for given drugs or diseases. The `score` represents the probability of the drug-disease relation to be in the `treats` class (range: [0-1])
 - Use the `/similarity` operation to retrieve the most similar drugs or diseases. The `score` in the `/similarity` operation represents the cosine embedding similarity (range: [0-1])
 - Use the `/models` operation to get information about the OpenPredict prediction model.
 - Use the `/embeddings` operation to add new model embeddings.

**Modes of Access**

[The OpenPredict API](https://openpredict.semanticscience.org/) is maintained by the Clinical Data Knowledge Provider

**Use Cases**
* [Jupyter Notebook](https://github.com/MaastrichtU-IDS/translator-openpredict/blob/master/resources/openpredict-examples.ipynb)

**Technical User Guide**
* [Documentation](https://github.com/MaastrichtU-IDS/translator-openpredict)
* [OpenPredict Python package](https://pypi.org/project/openpredict/) to train and serve a new model.
* [OpenPredict source code](https://github.com/fair-workflows/openpredict)
* [Testing](https://github.com/MaastrichtU-IDS/translator-openpredict/blob/master/TESTING.md)
* [Contributing](https://github.com/MaastrichtU-IDS/translator-openpredict/blob/master/CONTRIBUTING.md)


**Knowledge sources Accessed**
* OMIM from [PREDICT reference dataset](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3159979/)
* DrugBank from [PREDICT reference dataset](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3159979/)
* [COHD](https://github.com/NCATSTranslator/Translator-All/wiki/COHD-KP)
* Embeddings:
  - DrugBank-OMIM [PREDICT reference dataset](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3159979/)
  - [NeuroDKG](https://github.com/MaastrichtU-IDS/neuro_dkg), a curated database of neurological diseases and the drugs that can be used to treat them
  - Embeddings generated from clinical co-occurrence counts from [COHD](https://github.com/NCATSTranslator/Translator-All/wiki/COHD-KP)

**Source Code**

OpenPredict API: [https://github.com/MaastrichtU-IDS/translator-openpredict](https://github.com/MaastrichtU-IDS/translator-openpredict)


**Contact**
* Michel Dumontier

Service supported by the [NCATS Translator project](https://ncats.nih.gov/translator/about)
