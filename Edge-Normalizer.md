[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

The [Biolink Model](https://biolink.github.io/biolink-model/) defines allowed predicates in the Translator ecosystem.  Ingesting data from arbitrary sources requires mapping predicates in those sources to Translator predicates.

The [Biolink Lookup Service](https://bl-lookup-sri.renci.org/apidocs/) can find predicates if they have an exact mapping in the model.  The EdgeNormalization service takes this a step further, and attempts to find the best match to a Biolink predicate, even if there is not an explicit mapping.  Usually, this tool will not be called during the operation of a Translator query, but will be used by KP teams during the ingest of data into a Translator resource.

Most users will use the [public service](https://edgenormalization-sri.renci.org/apidocs), but instructions for deploying a new instance are given below.

# Usage

## Basic Usage

The Edge Normalizer has a single non-TRAPI endpoint, `/resolve_predicate`, which takes a CURIE representing a relationship, and returns the best match in the biolink model for that query.

CURL Example:
```
curl -X GET "https://edgenormalization-sri.renci.org/resolve_predicate?predicate=SEMMEDDB%3ACAUSES&version=latest" -H  "accept: application/json"
```

Response:
```
{
  "SEMMEDDB:CAUSES": {
    "identifier": "biolink:causes",
    "label": "causes"
  }
}
```

More examples of calling the service, including calling with multiple input CURIES, are given in the [examples notebook](https://github.com/TranslatorSRI/EdgeNormalization/tree/master/documentation/EdgeNormalization.ipynb).

## Further Usage Documentation

For examples of service usage, see the example [notebook](https://github.com/TranslatorSRI/EdgeNormalization/documentation/EdgeNormalization.ipynb).

# Deployment

Nodenormalizer runs as a pair of docker containers, one running a redis-server, and one running the webserver.  Details for standing up these docker containers, loading them with data, and deploying them is found at the README file on the [github repository](https://github.com/TranslatorSRI/NodeNormalization)

## Issues

For reporting or reviewing issues related to Node Normalization, visit the [Github Issues](https://github.com/TranslatorSRI/NodeNormalization/issues).

# Links

* **Live Interface** https://nodenormalization-sri.renci.org/docs
* **Github Repository** https://github.com/TranslatorSRI/NodeNormalization
* **SmartAPI Registry** http://smart-api.info/registry?q=95b84739a360f89aff4ea1364c2ac242
