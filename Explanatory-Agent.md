[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description
The explanatory autonomous relay agent (xARA) utilizes a case-based reasoning (CBR) approach to execute ARS queries by obtaining results from multiple knowledge providers (KPs) and relies on natural language understanding models to seek explanations in the biomedical literature to rank KP’s results.  
The xARA executes five steps to answer queries: Query analysis, KP selection, Ranking results, Grouping results, and Response.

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

# User Guide
* [TRAPI Interface](http://explanatory-agent.azurewebsites.net/)
* [SmartAPI Registration](http://smart-api.info/registry?q=20051e07e2e70ecba18e6bf8f2ca680b)

Explanatory Agent handles incoming TRAPI queries and returns results in TRAPI format.

A usage guide to post queries and examine their results can be found here.

# Knowledge Providers Accessed

<!-- List of Translator Knowledge Providers Accessed --------------------------------------------->

<!-- Current list extracted from https://docs.google.com/spreadsheets/d/1mLrtcS_7G3-dZk131psKmgf_vch5MQFqM1mUkrsP968/edit?pli=1#gid=166879927 -->

* [Genetic Knowledge Provider](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/Genetic-Knowledge-Provider)
* [Molecular Data Knowledge Provider](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/Molecular-Data-Provider)
* Clinical Data Knowledge Provider
  * [Clinical Open Health Data](https://github.com/WengLab-InformaticsResearch/cohd_api)
  * [OpenPredict API](https://openpredict.semanticscience.org/)
  * [Translator Knowledge Collaboratory API](https://smart-api.info/ui/89054eff6ee6d91641d278d9ffdb3993)
* Multiomics Knowledge Provider
  * [Wellness Knowledge Provider API](https://smart-api.info/ui/02af7d098ab304e80d6f4806c3527027)
  * [Drug Response Knowledge Provider API](https://smart-api.info/ui/adf20dd6ff23dfe18e8e012bde686e31)
  * [TCGA Mutation Knowledge Provider API](https://smart-api.info/ui/5219cefb9d2b8d5df08c3a956fdd20f3)
  * [Clinical Risk Knowledge Provider API](https://smart-api.info/ui/1bef5ecbb0b9aee90023ce9faa2c8974)

# Issue Support
To declare an issue:
  * Browse to: https://github.com/NCATSTranslator/Explanatory-Agent/issues
  * Create a new issue by selecting the "New issue" button.
  * Populate the form displayed. Please enter a concise description of the issue. Include test data if available.

# Source Code

* [Jupyter Notebook Implementation](https://github.com/NCATSTranslator/Explanatory-Agent)
* [Explanatory Agent](https://github.com/NCATSTranslator/Explanatory-Agent/tree/master/Agent)

# Deployment Pipeline

# External Documentation
 * [Explanatory Agent System Design](https://github.com/NCATSTranslator/Explanatory-Agent/blob/master/Explanatory%20Agent%20System%20Design.pdf)