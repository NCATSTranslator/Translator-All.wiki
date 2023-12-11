**Homepage URL**: https://monarchinitiative.org/

**Description**:
The Monarch Initiative Knowledge Graph (KG) is a reference implementation of the Biolink model specification. The KG contains data from the Monarch Initiative aggregated database as well as several OBO ontologies. These data sources provide links between diseases, phenotypes, genomic features across human and non-human organisms. The KG is built using the knowledge graph exchange (KGX) framework, which transforms a variety of standard formats, such as RDF, OWL, and TRAPI JSON, to nodes and edges CSV files that are uploaded into Neo4J. The [TRAPI API](https://github.com/NCATSTranslator/ReasonerAPI) is built using [PLATER](https://github.com/NCATSTranslator/Translator-All/wiki/Plater), a tool that creates a TRAPI service given a Biolink compliant instance of Neo4J.

**Example record**:
![image](https://github.com/NCATSTranslator/Translator-All/assets/26254388/a4886b2f-157f-4eed-b7ef-2eb304183f53)
![image](https://github.com/NCATSTranslator/Translator-All/assets/26254388/d7e01de2-f464-40b4-ad8a-0154d241bc71)
![image](https://github.com/NCATSTranslator/Translator-All/assets/26254388/f32979c2-4666-4821-b10c-6e07841e8be6)

**Additional links**:
* A tracker for issues can be found at https://github.com/monarchinitiative/monarch-ingest.
* A TRAPI endpoint is available at  https://trapi.monarchinitiative.org/docs. 
* KGX nodes and edges files can be downloaded from https://archive.monarchinitiative.org/202012/kgx/.  
* The resource is registered in the Translator SmartAPI Registry at https://smart-api.info/registry/translator?q=1a41e3cd15f2b3bfa21c99900bfa1720.
* Translator Ontology Knowledge Graph: Back-end Ubergraph triplestore wrapped as the [**Ontology Service, documented here**](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Ontology-Service).
* For more information, contact the [SRI team](https://github.com/NCATSTranslator/Translator-All/wiki/Standards-and-Reference-Implementation-(SRI)).


