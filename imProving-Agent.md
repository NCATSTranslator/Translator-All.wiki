[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description
imProving Agent is Autonomous Reasoning Agent built on top of [Scalable Precision Medicine Oriented Knowledge Engine (SPOKE)](https://spoke.ucsf.edu/) and is part of the [NCATS Biomedical Data Translator Network](https://ncats.nih.gov/translator). It aims to improve user queries by utilizing EHR and multi-omic cohorts to extract the best knowledge for a given concept. Use these links to find out more about [imProving Agents's Data](https://www.cgl.ucsf.edu/home/meng/spoke/docs/index.html), its [algorithms](https://www.nature.com/articles/s41467-019-11069-0), or some of its [multi-omic cohort data](https://www.nature.com/articles/nbt.3870).
## SPOKE

A biomedical knowledge metagraph (~25 sources), reasoning to support facts from empirical evidences (electronic Health Records, multi-omics studies)

# Team Contact:
Overall: Sui Huang  
SPOKE: Sergio Baranzini  
Project Management: Jennifer Dougherty  
Data Modeling: Karthik Soman  
Technical: Brett Smith  


# Translator Reasoner API

Supports TRAPI 0.9.2 with 1.0.0 support in the works

# Knowledge Providers Accessed

* Multiomics Provider - BigGIM, Disease Risk Models, COVID-19
* COHD
* Text Mining
* Genetics Provider (planned pending TRAPI 1.0)

# Source Code

## imProving Agent
https://github.com/suihuanglab/improving-agent
* Takes query from ARS and extracts a graph q (output graph) from its internal Knowledge Network (SPOKE)
* Queries KPs for relevant edge metadata that can be used in ranking, e.g. EHR co-occurrence
* Checks empirical evidence from raw data of cohorts (EHR and multi-omics studies)

## SPOKE PSEVs:
https://github.com/baranzini-lab/PSEV/

# External Documentation
* [SPOKE](https://spoke.ucsf.edu/)
* [SPOKE Data](https://www.cgl.ucsf.edu/home/meng/spoke/docs/index.html)
* [imProving Agent GUI](https://evidara.healthdatascience.cloud/)
* [imProving Agent Example Notebook](https://github.com/suihuanglab/improving-agent/blob/master/examples/improving_agent_examples.ipynb)