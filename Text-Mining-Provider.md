[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Brief Overview

The Text Mining Provider surfaces subject-predicate-object assertions derived from the application of natural language processing (NLP) algorithms to the [PubMed Central](https://www.ncbi.nlm.nih.gov/pmc/) open-access collection of publications plus additional titles and abstracts from PubMed. Note that text-based assertions, while providing valuable information, must be interpreted with caution, as NLP algorithms may introduce inaccurate assertions.

**Example Edge:** 
![image](https://github.com/NCATSTranslator/Translator-All/assets/26254388/51286856-e6ef-4ee8-8918-967f66f437d9)

**License/Restrictions:** None.

**URL:** http://smart-api.info/registry?q=978fe380a147a8641caf72320862697b; http://smart-api.info/registry?q=71fa2e0f0f1fe1ec67f4ddb719db5ef3

# Detailed Description

The Text Mining Provider aims to provide an up-to-date, Biolink-compatible, knowledge graphs (KGs) composed of assertions mined from the available biomedical literature. Two flavors of KGs are provided:
1. A concept cooccurrence KG where nodes are ontology concepts and links between nodes reflect the cooccurrence of the concepts in text, e.g. in the same sentence or abstract. Edges are scored using the Normalized Google Distance metric.
2. A KG composed of text-mined assertions where the nodes are ontology concepts and the edges represent explicitly defined BioLink relations between the two concepts.

## Team Contact:
Bill Baumgartner

# Interfaces

See [Available Knowledge Graphs](https://github.com/NCATSTranslator/Text-Mining-Provider-Roadmap/blob/master/README.md#available-knowledge-graphs).

# Knowledge Sources

* Public biomedical literature archives (like PubMed).
* See also [Concept Recognition](https://github.com/NCATSTranslator/Text-Mining-Provider-Roadmap/blob/master/README.md#concept-recognition).

# Source Code

See [Associated Code Repositories](https://github.com/NCATSTranslator/Text-Mining-Provider-Roadmap/blob/master/README.md#associated-code-repositories).

# External Documentation

See the [![Text Mining Provider roadmap](https://img.shields.io/github/stars/NCATSTranslator/Text-Mining-Provider-Roadmap?label=Text-Mining-Provider-Roadmap&style=social)](https://github.com/NCATSTranslator/Text-Mining-Provider-Roadmap) for details on the development status and implementation plans for the NCATS Translator Text Mining Provider. The referenced repository includes, among others:
* a [project board](https://github.com/NCATSTranslator/Text-Mining-Provider-Roadmap/projects/1) to monitor progress of the milestones from the initial Text Mining Provider proposal
* [facility to request new text mining targets and to report errors](https://github.com/NCATSTranslator/Text-Mining-Provider-Roadmap/issues/new/choose)
* the [performances of component tools](https://github.com/NCATSTranslator/Text-Mining-Provider-Roadmap/blob/master/README.md#evaluation-of-concept-recognition-on-the-craft-test-corpus) being used by the Text Mining Provider
* the [status of ongoing work](https://github.com/NCATSTranslator/Text-Mining-Provider-Roadmap/issues?q=is%3Aissue+is%3Aopen+label%3A%22in+progress%22) related to the Text Mining Provider
