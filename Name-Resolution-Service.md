## Introduction

The operation of Translator relies heavily on Compact URIs (CURIEs); see [here](https://docs.google.com/spreadsheets/d/1C8hKXacxtQC5UzXI4opQs1r4pBJ_5hqgXrZH_raYQ4w/edit#gid=1581951609) for a Translator glossary.

This [service](https://name-resolution-sri.renci.org/docs) takes lexical strings and attempts to map them to identifiers (curies) from a vocabulary or ontology.  The lookup is not exact, but includes partial matches.

Multiple results may be returned representing possible conceptual matches, but all of the identifiers have been 
correctly normalized using the [NodeNormalization service](https://nodenormalization-sri.renci.org/apidocs).


## Usage

The Biolink Lookup Service is a convenient wrapper around the [Biolink Model Toolkit](https://github.com/biolink/biolink-model-toolkit).  It is not a TRAPI service, but instead allows users to find ancestors, descendants, and properties of biolink categories and predicates.  For example, the following curl string will look up the ancestors of the chemical substance category in version 1.7.0 of the biolink model:

```
curl -X GET "https://bl-lookup-sri.renci.org/bl/chemical_substance/ancestors?version=1.7.0" -H "accept: application/json"
```

Response:
```
["biolink:MolecularEntity","biolink:BiologicalEntity","biolink:NamedThing","biolink:Entity"]
```

Many more examples can be seen in the [Documentation Notebook](https://github.com/TranslatorSRI/NameResolution/blob/master/documentation/NameResolution.ipynb)

## Reporting an Issue

Issues with the Name Resolution Service can be reported and viewed at the services github repository [here](https://github.com/TranslatorSRI/NameResolution/issues).

## Deployment

The service can be built into a docker container, deployable using docker or kubernetes.  Details are given in the [github README](https://github.com/TranslatorSRI/bl_lookup)

## Links

* **Running Instance**: https://bl-lookup-sri.renci.org/apidocs/
* **Github Repository**: https://github.com/TranslatorSRI/bl_lookup
* **SmartAPI Registration**: http://smart-api.info/registry?q=9df83f691d5fa0d8eb9c9f5f6b6ebb39

Info Needed https://github.com/TranslatorSRI/NameResolution