[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description
The explanatory autonomous relay agent (xARA) utilizes a case-based reasoning (CBR) approach to execute ARS queries by obtaining results from multiple knowledge providers (KPs) and relies on natural language understanding models to seek explanations in the biomedical literature to rank KP’s results.  
The xARA executes five steps to answer queries: query analysis, KP selection, results in ranking, results grouping, and response.

The current Explanatory Agent Workflow consists of:
* Analogical reasoning engine
* Ranking results through explanations
  * Explanatory evidence via NLU model
  * Explanatory evidence via other methods
* [User-centered working group](https://drive.google.com/drive/folders/1Yq9UGmiH1pY74jhKxM40z2nR6WGU3Ykv?usp=sharing)
* [Translator Quality Management System (QMS)](https://drive.google.com/file/d/1GfpJWG_TLShshbZRf-cnHCNTrehHS2qA/view?usp=sharing)


# Team Contact:
* Rosina Weber (rosina@drexel.edu)
* Eugene Hinderer (ehinderer@tuftsmedicalcenter.org)

# Translator Reasoner API
* [TRAPI Compatible Link](http://explanatory-agent.azurewebsites.net/)

# Knowledge Providers Accessed

<!-- List of Translator Knowledge Providers Accessed --------------------------------------------->

<!-- Current list extracted from https://docs.google.com/spreadsheets/d/1mLrtcS_7G3-dZk131psKmgf_vch5MQFqM1mUkrsP968/edit?pli=1#gid=166879927 -->

* [Genetic Knowledge Provider](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/Genetic-Knowledge-Provider)
* [Molecular Data Provider](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/Molecular-Data-Provider)
* [Clinical Data Provider](https://github.com/WengLab-InformaticsResearch/cohd_api)

# Source Code

* [Jupyter Notebook Implementation](https://github.com/NCATSTranslator/Explanatory-Agent)
* [Explanatory Agent](https://github.com/NCATSTranslator/Explanatory-Agent/tree/master/Agent)
* [CBB Code](https://github.com/NCATSTranslator/Explanatory-Agent/tree/master/CBB)

# Deployment Pipeline

# External Documentation

T.B.D.