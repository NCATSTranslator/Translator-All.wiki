## BioThings Explorer (BTE)

[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

**BioThings Explorer (BTE)** is a tool for querying a federated knowledge graph based on the SmartAPI registry.  BTE can be accessed at our centralized instance at https://api.bte.ncats.io/v1/query/.  Or, because all API calls are executed at query time, BTE can also be installed locally to dispatch API calls directly from your server.

* TRAPI endpoint: https://api.bte.ncats.io/v1/query/
* Smart API Registry link: https://smart-api.info/registry?q=dc91716f44207d2e1287c727f281d339

**_Use Cases_** 
* BTE successfully returns results for all test queries in https://github.com/NCATSTranslator/testing/, except for the ones that are actively being worked on in [the issues](https://github.com/NCATSTranslator/testing/issues) and [tagged with "Exploring Agent"](https://github.com/NCATSTranslator/testing/issues?q=is%3Aissue+is%3Aopen+label%3A%22Exploring+Agent%22)

**_Knowledge Providers Accessed_**
* Clinical Data Provider
* Exposure Provider
* Genetics Knowledge Provider
* Molecular Data Provider
* Multiomics Provider
* Text Mining Provider
* Service Provider

**_Source Code_**
* All source code is in https://github.com/biothings/BioThings_Explorer_TRAPI, including links to example valid queries

**_External Documentation_** 
* Currently all documentation is at https://github.com/biothings/BioThings_Explorer_TRAPI
