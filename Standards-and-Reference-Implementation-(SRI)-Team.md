[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

The SRI Team is tasked with developing and implementing the standards and references necessary to support R&D of the Translator system.

## Team Contact:
PIs - Chris Bizon, Chris Mungall, Matt Brush
 
Max Wang, Abrar Mesbah, Carrie Pasfield, Gaurav Vaidya, Kenny Morton, Yaphet Kebede, Tim Putman, Kevin Schaper, Nomi Harris, Sierra Moxon, Tursynay Issabekova, Richard Bruskiewich, Jim Balhoff, Kara Fecho. 

## SRI Supported Tools

### NodeNormalization Service

[![NodeNormalization](https://img.shields.io/github/stars/TranslatorIIPrototypes/NodeNormalization?label=NodeNormalization&style=social)]
(https://github.com/TranslatorIIPrototypes/NodeNormalization)

Node normalization takes a CURIE, and returns, the preferred CURIE for this entity, all other known equivalent identifiers for the entity, and semantic types for the entity as defined by the [Biolink Model](https://biolink.github.io/biolink-model/)

* [Node Normalizer wiki page](https://github.com/NCATSTranslator/Translator-All/wiki/Node-Normalizer)
* Open API: https://nodenormalization-sri.renci.org/1.1/docs
* [NodeNormalization Jupyter Notebook](https://github.com/TranslatorIIPrototypes/NodeNormalization/blob/master/documentation/NodeNormalization.ipynb) for documentation

### EdgeNormalization Service

[![EdgeNormalization](https://img.shields.io/github/stars/TranslatorIIPrototypes/EdgeNormalization?label=EdgeNormalization&style=social)](https://github.com/TranslatorIIPrototypes/EdgeNormalization)

The [Biolink Model](https://biolink.github.io/biolink-model/) defines allowed predicates in the Translator ecosystem. Ingesting data from arbitrary sources requires mapping predicates in those sources to Translator predicates.

The [Biolink Lookup Service](https://bl-lookup-sri.renci.org/apidocs/) can find predicates if they have an exact mapping in the model. The EdgeNormalization service takes this a step further, and attempts to find the best match to a Biolink predicate, even if there is not an explicit mapping.

* [Edge Normalizer wiki page](https://github.com/NCATSTranslator/Translator-All/wiki/Edge-Normalizer)
* Open API: https://edgenormalization-sri.renci.org/apidocs/
* [EdgeNormnalization Jupyter Notebook](https://github.com/TranslatorIIPrototypes/EdgeNormalization/blob/master/documentation/EdgeNormalization.ipynb) for documentation

### NameResolution

This service takes lexical strings and attempts to map them to identifiers (curies) from a vocabulary or ontology.
The lookup is not exact, but includes partial matches.

[![NameResolution](https://img.shields.io/github/stars/TranslatorIIPrototypes/NameResolution?label=NameResolution&style=social)](https://github.com/TranslatorIIPrototypes/NameResolution)

* [Name Resolution Service wiki page](https://github.com/NCATSTranslator/Translator-All/wiki/Name-Resolution-Service)
* Open API: https://name-resolution-sri.renci.org/docs
* [NameResolution Jupyter Notebook](https://github.com/TranslatorIIPrototypes/NameResolution/blob/master/documentation/NameResolution.ipynb) for documentation

### Biolink Model

The purpose of the Biolink Model is to provide a high-level data model of biological entities (genes, diseases, phenotypes, pathways, individuals, substances, etc), their properties, and relationships, as well as to enumerate ways in which they can be associated. The specification of the Biolink Model is a [single YAML file](https://github.com/biolink/biolink-model/blob/master/biolink-model.yaml) built using [linkml](https://github.com/linkml).

[![BiolinkModel](https://img.shields.io/github/stars/biolink/biolink-model?label=BiolinkModel&style=social)](https://github.com/biolink/biolink-model) Biolink Model 
* Documentation: [Biolink Model](https://biolink.github.io/biolink-model/)

### Biolink Model Toolkit

Biolink Model Toolkit (BMT): A Python API for working with the [Biolink Model](https://github.com/biolink/biolink-model). BMT provides utility functions to look up Biolink Model for classes, relations, and properties based on Biolink CURIEs or external CURIEs that have been mapped to Biolink Model.

[![BiolinkModelToolkit](https://img.shields.io/github/stars/biolink/biolink-model-toolkit?label=BiolinkModelToolkit&style=social)](https://github.com/biolink/biolink-model-toolkit) Biolink Model Toolkit
* Documentation: [Biolink Model Toolkit](https://biolink.github.io/biolink-model-toolkit/)

### Knowledge Graph Exchange

KGX is a utility library and set of command-line tools for exchanging data in Knowledge Graphs (KGs).
The tooling here is partly generic but intended primarily for building the translator-knowledge-graph, and thus expects KGs to be [Biolink Model](https://biolink.github.io/biolink-model/) compliant.

[![KGX](https://img.shields.io/github/stars/biolink/kgx?label=KGX&style=social)](https://github.com/biolink/kgx) KGX
* Documentation: [KGX](https://biolink.github.io/kgx/)
* [**KG Hub** for Shared Knowledge Graphs](https://github.com/NCATSTranslator/Translator-All/wiki/Shared-Translator-Knowledge-Graphs)

### Biolink Model Lookup Service

[![BiolinkModelLookupService](https://img.shields.io/github/stars/TranslatorIIPrototypes/bl_lookup?label=bl_lookup&style=social)](https://github.com/TranslatorIIPrototypes/bl_lookup) Biolink Model Lookup Service
  * [Biolink Model Lookup Service wiki page](https://github.com/NCATSTranslator/Translator-All/wiki/Biolink-Lookup-Service)
  * Open API: https://bl-lookup-sri.renci.org/apidocs/

### TRAPI conversion
* [Reasoner Converter](https://github.com/TranslatorSRI/reasoner-converter)
* [TRAPI Conversion wiki page](https://github.com/NCATSTranslator/Translator-All/wiki/TRAPI-Conversion)

### Plater

Suppose you have constructed a biolink-compliant knowledge graph, and want to deploy it as a TRAPI endpoint with limited fuss. Plater is a web server that automatically exposes a Neo4j instance through [TRAPI](https://github.com/NCATSTranslator/ReasonerAPI) compliant endpoints.

* [Plater](https://github.com/TranslatorSRI/Plater)
* [Plater wiki page](https://github.com/NCATSTranslator/Translator-All/wiki/Plater)

### Pydantic Models
* [Reasoner Pydantic](https://github.com/TranslatorSRI/reasoner-pydantic)

### SRI Services
* [SRI Ontology Services wiki page](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Ontology-Service)

### SRI Reference Knowledge Graph

Monarch Initiative provides a reference knowledge graph that transforms human and non-human data sources to a Biolink Model compliant knowledge graph.  

* [SRI Reference Knowledge Graph wiki page](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Reference-Knowledge-Graph)