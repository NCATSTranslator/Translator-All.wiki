[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

See the [Clinical Data Provider prototype Kick-off presentation PDF](https://github.com/NCATSTranslator/NCATSTranslator.github.io/raw/master/presentations/Translator_2020_Kick-Off_Presentation-Clinical_Data_Services.pdf).

## Team Contact:

# Interfaces

## Translator Reasoner API

* COHD Reasoner API at http://cohd.io/api
* COHD Reasoner API on Smart API at http://cohd.smart-api.info/
* Reasoner API for Data2Services (see below) over BioLink RDF at http://api.trek.semanticscience.org (see on [GitHub](https://github.com/MaastrichtU-IDS/d2s-api))

## Data2Services

* Into-the-graph web UI to browse a BioLink RDF triplestore leveraging metadata and services at http://trek.semanticscience.org

# Knowledge Sources

## Columbia Open Health Data (COHD)

[![COHD](https://img.shields.io/github/stars/WengLab-InformaticsResearch/cohd_api?label=cohd-api&style=social)](https://github.com/WengLab-InformaticsResearch/cohd_api)

* Clinical associations mined from observational EHR data
* Conditions, drugs, procedures, gender, race, ethnicity
* EHR prevalence and Co-occurrence count
* Associations calculated from EHR prevalence and co-occurrence count
* Privacy protection measures

# Source Code

## Data2Services

* GitHub repositories for Data2Services [project template](https://github.com/MaastrichtU-IDS/d2s-transform-template) and [command line interface](https://github.com/MaastrichtU-IDS/d2s-cli).
* A framework and Command Line Interface for building and deploying Translator data and services in a reproducible manner.
* Documentation and tools to transform your data to a BioLink-compliant RDF knowledge graph
* Automatically deploy a Reasoner API over a [BioLink-compliant](https://biolink.github.io/biolink-model/docs/) RDF triplestore
* Deploy additional interfaces to explore the knowledge graph

### Deployment

```shell
pip install d2s cwlref-runner
d2s init my-project
```

> Docker must be installed.

# External Documentation

## Data2Services

* Data2Services documentation at https://d2s.semanticscience.org and
 [![Data2Services documentation](https://img.shields.io/github/stars/MaastrichtU-IDS/d2s-documentation?label=d2s-documentation&style=social)](https://github.com/MaastrichtU-IDS/d2s-documentation)
