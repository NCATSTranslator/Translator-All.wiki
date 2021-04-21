## Semantic Medline Database (June 2020 Release)

The June 2020 release 4.2 release of the Semantic Medline Knowledge graph, which included COVID19 literature, was imported (using a [SemMedDb KG processing pipeline applying some filtering](https://github.com/NCATS-Tangerine/semmed-biolink)) into a [Semantic Medline Database KGX-formatted Knowledge Graph](https://github.com/NCATSTranslator/semmeddb-biolink-kg).


## Translator SRI Reference Knowledge Graph

### Overview

The SRI knowledge graph is a reference implementation of the Biolink model specification.  It contains data from the Monarch Initiative aggregated database as well as several OBO ontologies.  These data sources provide links between diseases, phenotypes, genomic features across human and non human organisms.  It is built using the knowledge graph exchange (KGX) framework, which transforms a variety of standard formats, such as RDF, OWL, and TRAPI JSON, to nodes and edges CSV files that are uploaded into Neo4J.  The [TRAPI API](https://github.com/NCATSTranslator/ReasonerAPI) is built using [PLATER](https://github.com/NCATSTranslator/Translator-All/wiki/Plater), a tool that creates a TRAPI service given a Biolink compliant instance of Neo4J.

### Stats

The graph contains 50 unique Biolink predicates, 40 Biolink classes, 21 mixin classes, 16 million nodes, and 38 million edges.
Future plans
In future releases we will add additional sources to the reference graph using KGX to create a meta knowledge graph from multiple Translator knowledge providers.

### Access

A tracker for issues can be found at https://github.com/TranslatorSRI/reference-kg.  A Neo4J browser is available on http://scigraph.ncats.io/browser/.  A TRAPI endpoint is available at  https://trapi.monarchinitiative.org/docs. KGX nodes and edges files can be downloaded from https://archive.monarchinitiative.org/202012/kgx/.  The resource is registered in the Translator SmartAPI Registry at https://smart-api.info/registry/translator?q=1a41e3cd15f2b3bfa21c99900bfa1720.

For more information, contact the [SRI team](https://github.com/NCATSTranslator/Translator-All/wiki/Standards-and-Reference-Implementation-(SRI)).

## Translator Ontology Knowledge Graph

Back-end Ubergraph triplestore wrapped as the [**Ontology Service, documented here**](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Ontology-Service).
