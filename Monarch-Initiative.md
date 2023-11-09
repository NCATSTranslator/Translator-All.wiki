## Monarch Initiative

## Monarch Knowledge Graph (aka, SRI Reference Knowledge Graph)

### Overview

The SRI knowledge graph is a reference implementation of the Biolink model specification.  It contains data from the Monarch Initiative aggregated database as well as several OBO ontologies.  These data sources provide links between diseases, phenotypes, genomic features across human and non-human organisms.  It is built using the knowledge graph exchange (KGX) framework, which transforms a variety of standard formats, such as RDF, OWL, and TRAPI JSON, to nodes and edges CSV files that are uploaded into Neo4J.  The [TRAPI API](https://github.com/NCATSTranslator/ReasonerAPI) is built using [PLATER](https://github.com/NCATSTranslator/Translator-All/wiki/Plater), a tool that creates a TRAPI service given a Biolink compliant instance of Neo4J.

### Access

A tracker for issues can be found at https://github.com/monarchinitiative/monarch-ingest.  A TRAPI endpoint is available at  https://trapi.monarchinitiative.org/docs. KGX nodes and edges files can be downloaded from https://archive.monarchinitiative.org/202012/kgx/.  The resource is registered in the Translator SmartAPI Registry at https://smart-api.info/registry/translator?q=1a41e3cd15f2b3bfa21c99900bfa1720.

For more information, contact the [SRI team](https://github.com/NCATSTranslator/Translator-All/wiki/Standards-and-Reference-Implementation-(SRI)).

## Translator Ontology Knowledge Graph

Back-end Ubergraph triplestore wrapped as the [**Ontology Service, documented here**](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Ontology-Service).
