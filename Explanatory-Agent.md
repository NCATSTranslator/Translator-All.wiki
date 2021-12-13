[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description
The explanatory autonomous relay agent (xARA) utilizes a case-based reasoning (CBR) approach to execute ARS queries by obtaining results from multiple knowledge providers (KPs) and relies on natural language understanding models to seek explanations in the biomedical literature to rank KP’s results.  
The xARA executes five steps to answer queries: Query analysis, KP selection, Ranking results, Grouping results, and Response.

The current Explanatory Agent Workflow consists of:
* Analogical reasoning engine
* Ranking results through explanations
  * Explanatory evidence via NLU model
  * Explanatory evidence via other methods
* [Translator Quality Management System (QMS)](https://drive.google.com/file/d/1GfpJWG_TLShshbZRf-cnHCNTrehHS2qA/view?usp=sharing)


# Team Contact:
* Rosina Weber (rosina@drexel.edu)
* Eugene Hinderer (ehinderer@tuftsmedicalcenter.org)

# User Guide
* [TRAPI Interface](https://smart-api.info/ui/bd7e521be4c52d80b2c5cbd75a065a32)

To interact with the web service, you may send queries directly or via the SmartAPI Swagger interface. Please refer to our page on the [SmartAPI Registry](http://smart-api.info/registry?q=bd7e521be4c52d80b2c5cbd75a065a32) for the latest URL. The Swagger interface contains a sample query you may send to review our response.

# Knowledge Providers Accessed

<!-- List of Translator Knowledge Providers Accessed --------------------------------------------->

<!-- Current list extracted from https://docs.google.com/spreadsheets/d/1mLrtcS_7G3-dZk131psKmgf_vch5MQFqM1mUkrsP968/edit?pli=1#gid=166879927 -->

* [Genetic Knowledge Provider](https://smart-api.info/ui/875ba6bb674276255c4b62c756d616f3)
* [Molecular Data Knowledge Provider](https://smart-api.info/ui/8f76fc8ae4cca70daa1a887265ec4073)
* Clinical Data Knowledge Provider
  * [Clinical Open Health Data](https://smart-api.info/ui/51c178099fa2dc99b5d8fff8bf9f1a0d)
  * [OpenPredict API](https://smart-api.info/ui/e9f69b81e755e163fdf6c41a2b5e07c0)
* [Multiomics Knowledge Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Provider)
  * [Big GIM I](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-I)
  * [Big GIM II: Drug Response Knowledge Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Drug-Response-KP)
  * [Big GIM II: TCGA Mutation Knowledge Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Tumor-gene-mutation-KP)
  * [Clinical EHR Risk Knowledge Provider](https://github.com/NCATSTranslator/Translator-All/wiki/EHR-Risk-KP)
  * [Wellness Knowledge Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Wellness-KP)
* [Connections Hypothesis Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Connections-Hypothesis-Provider)
* Service Provider
  * [MyGene.info](https://github.com/biothings/mygene.info)
  * [MyVariant.info](https://github.com/biothings/myvariant.info)
  * [MyDisease.info](https://github.com/biothings/mydisease.info)
* [Exposures Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Exposures-Provider)
  * [ICEES+KP](https://github.com/NCATSTranslator/Translator-All/wiki/Exposures-Provider-ICEES)
  * [CAM KP](https://github.com/NCATSTranslator/Translator-All/wiki/CAM-KP)
* [Text Mining Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Text-Mining-Provider)
* [SPOKE KP](https://github.com/NCATSTranslator/Translator-All/wiki/Ranking-Agent)
* [RTX-KG2](https://github.com/NCATSTranslator/Translator-All/wiki/Expander-Agent)

# Issue Support
To declare an issue:
  * Browse to: https://github.com/NCATSTranslator/Explanatory-Agent/issues
  * Create a new issue by selecting the "New issue" button.
  * Populate the form displayed. Please enter a concise description of the issue. Include test data if available.

# Source Code

* [Explanatory Agent](https://github.com/NCATSTranslator/Explanatory-Agent/tree/master/Agent)

# Deployment Pipeline
The Explanatory Agent web service has been tested on Ubuntu 20.04. Any other Ubuntu versions or operating systems are unsupported. The following software is required to be installed before proceeding:
* [Python 3.8](https://www.python.org/downloads/release/python-380/)
* [Pipenv](https://pypi.org/project/pipenv/)
* [PostgreSQL](https://www.postgresql.org/download/)
* [Docker](https://www.docker.com/)

Once the above software is installed on your system, perform the following steps:
* Configure the PostgreSQL database:
  * Create a database named xARA.
    * Ensure a user is present with read and write permissions. By default, a user named `postgres` will be created when the software is installed.
  * Run `run.sh` to start the Docker container for the xARA web service. If you have created a non-default user in step 1b, you must set environment variables before running this step. Refer to the Dockerfile in the base directory for environment variable names.
  * Run the ETL process to populate the PostgreSQL database:
    * Open a command line terminal at xARA_ETL/
    * Configure a Python Pip environment with the command `pipenv install –deploy`
      * Run src/modMain.py to populate the xARA database.
  * Connect to [https://localhost](https://localhost/) and from within the Swagger UI run the example for the query/ endpoint.
  * Once you receive a 200 response from the example query your xARA web service is running and ready to accept queries.
# External Documentation
 * [Explanatory Agent Overview](https://github.com/NCATSTranslator/Explanatory-Agent/blob/master/Explanatory%20Agent%20System%20Design.pdf)  
 * Explanation Container in Case-Based Biomedical Question-Answering