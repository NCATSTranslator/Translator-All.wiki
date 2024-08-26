**Homepage Link**: 

**Description**: Translator OpenPredict KP is a collection of machine learning models to predict `drug`-`treats`-`disease` and `drug`-`interacts_with`-`protein` relations. `drug`-`treats`-`disease` predictions are based on a similarity-based machine learning approach called [PREDICT](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3159979/), which is implemented in the open-source [fair-workflows/openpredict](https://github.com/fair-workflows/openpredict) project. `drug`-`interacts_with`-`protein` predictions are based on a linear classifier using [ESM2](https://github.com/facebookresearch/esm) protein embeddings and [MolecularTransformer](https://github.com/mpcrlab/MolecularTransformerEmbeddings) drug embeddings to predict potential drug-targets interactions, where targets are proteins.

The OpenPredict API can be used to find drugs to treat a given disease, retrieve the most similar drugs and diseases (drug-drug and disease-disease pairs), and drug-target interactions. 
 - Use the `/query` operation to submit a [TRAPI](https://github.com/NCATSTranslator/ReasonerAPI) query to the service. Each result (and each corresponding knowledge graph edge) contains a `score` showing the prediction probability output of the machine learning model. The prediction probability indicates the confidence level of a model in its prediction based on the model's learned patterns, expressed as a percentage (range: [0-1]), reflecting the likelihood of the relation expressed by the knowledge graph edge. For example, a score of 0.8 from the OpenPredict model on the knowledge graph edge (drug X)-[treats]->(disease Y) can be interpreted as "The Translator OpenPredict model thinks there is an 80% likelihood that drug X treats disease Y."
 - Use the `/predict` operation to retrieve predictions for given drugs or diseases. The `score` represents the probability of the drug-disease relation to be in the `treats` class (range: [0-1])
 - Use the `/similarity` operation to retrieve the most similar drugs or diseases. The `score` in the `/similarity` operation represents the cosine embedding similarity, with higher values indicating greater similarity (range: [0-1])
 - Use the `/models` operation to get information about the OpenPredict prediction model.
 - Use the `/embeddings` operation to add new model embeddings.

**Modes of Access**

* [The OpenPredict API](https://openpredict.semanticscience.org/) is maintained by the Clinical Data Knowledge Provider
* Translator Reasoner API, registered as a [SmartAPI](https://openpredict.smart-api.info/)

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

* OpenPredict API: [https://github.com/MaastrichtU-IDS/translator-openpredict](https://github.com/MaastrichtU-IDS/translator-openpredict)
* TRAPI Predict Kit: [https://github.com/MaastrichtU-IDS/trapi-predict-kit](https://github.com/MaastrichtU-IDS/trapi-predict-kit)
* Predict Drug-Target: [https://github.com/MaastrichtU-IDS/predict-drug-target](https://github.com/MaastrichtU-IDS/predict-drug-target)

**Contact**
* Michel Dumontier

Service supported by the [NCATS Translator project](https://ncats.nih.gov/translator/about)
