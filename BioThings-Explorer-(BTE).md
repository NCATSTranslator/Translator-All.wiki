[Home](https://github.com/NCATSTranslator/Translator-All/wiki) / [Exploring Agent](https://github.com/NCATSTranslator/Translator-All/wiki/Exploring-Agent/) / BioThings Explorer (BTE)


## BioThings Explorer

BioThings Explorer is an application that can query a virtual, federated knowledge graph derived from the aggregated information in a network of biomedical web services. BioThings Explorer leverages semantically precise annotations of the inputs and outputs for each resource (captured in the [SmartAPI registry](https://smart-api.info/)), and automates the chaining of web service calls to execute multi-step graph queries. Because there is no large, centralized knowledge graph to maintain, BioThings Explorer is distributed as a lightweight application that dynamically retrieves information at query time. More information about BioThings Explorer can be found at https://explorer.biothings.io.

BTE's "creative mode" (which is called by the Tranlator UI to generate inferred relationships) is based on a series of explicitly-defined query templates, available [here](https://github.com/biothings/bte_trapi_query_graph_handler/tree/main/data/templates).  

The scoring/ranking of results in BTE incorporates a number of factors, including:
* the number of paths connecting the query node to the answer node
* the length of each path
* the number of redundant paths/edges
* the provenance of the edges (e.g., text-mined versus curated)
* the [Normalized Google Distance](https://en.wikipedia.org/wiki/Normalized_Google_distance) between nodes in the path

### Team Contacts
* [Andrew Su](https://sulab.org/author/andrew-i-su/)
* [Chunlei Wu](https://wulab.io/the-team-chunlei-wu)

### Source Code
* https://github.com/biothings/biothings_explorer - Primary code repository for BioThings Explorer

### External Documentation
* Preprint: [BioThings Explorer: a query engine for a federated knowledge graph of biomedical APIs](https://arxiv.org/abs/2304.09344)
* [BioThings Explorer Home Page](https://explorer.biothings.io/)