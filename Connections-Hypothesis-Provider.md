## [**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

Connections Hypothesis Provider is an service built by Dartmouth College in collaboration with Tufts University and IOMICS. 
Through our bayesian knowledge base we aim to provide probabilistic insight into the survival time for cancer patients given their known genetic profile and drug treatments.
We currently only support this insight into breast cancer though we do plan to expand into other cancer types.
Other future developments include the ability to expand our service such that ARAs may provide a wider range of evidence features. Possible features include tumor staging, expression, copy number, age of diagnosis, and more.

## Team Contact:
- Dr. Eugene Santos eugene.santos.jr@dartmouth.edu
# Interfaces

<!-- List of interfaces ----------------------------------------------------------------------------------------------->

<!--
Each item must be one of:
- Reasoner API vX.X.X
- [SmartAPI]({url of the form https://smart-api.info/ui/*})
    - [Bespoke OpenAPI - should be SmartAPI Registered]({url to Swagger UI, ReDoc, or OpenAPI schema})
- [KGX-Formatted Knowledge Graph Files](https://kgx.readthedocs.io/en/latest/)
All three are not required, though at least one is recommended :)
-->

## Translator Reasoner API
1.0.0

# Knowledge Sources
TCGA-BRCA from GDC: https://portal.gdc.cancer.gov/

# Source Code
Django Endpoint: https://github.com/di2ag/ConnectionsHypothesisProviderAPI

Query Engine: https://github.com/di2ag/bkb-pathway-provider

CHP python client: https://github.com/di2ag/chp_client

# External Documentation
CHP API: https://github.com/di2ag/chp_api

CHP client: https://github.com/di2ag/chp_client