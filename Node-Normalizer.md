[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

<!-- Brief tool description ------------------------------------------------------------------------------------------->

Node normalization takes a CURIE, and returns:

* The preferred CURIE for this entity
* All other known equivalent identifiers for the entity
* Semantic types for the entity as defined by the [Biolink Model](https://biolink.github.io/biolink-model/)

The data currently served by Node Normalization is created by the prototype project
[Babel](https://github.com/TranslatorSRI/Babel), which attempts to find identifier equivalences,
and makes sure that CURIE prefixes are BioLink Model compliant.  The NodeNormalization service, however,
is independent of Babel and as improved identifier equivalence tools are developed, their results
can be easily incorporated.

# Usage

## Basic Usage

The Node Normalizer contains both TRAPI and non-TRAPI interfaces.   The simplest usage is to send a curie (or a list of curies to the `/get_normalized_nodes` endpoint.  There are both GET and POST versions of this function (Note the use of the version number in the path.
This version will change over time. The current version, as of Sep 2023, is **1.3**).

CURL Example:
```
curl -X 'GET' \
  'https://nodenormalization-sri.renci.org/1.3/get_normalized_nodes?curie=MESH%3AD014867' \                    
  -H 'accept: application/json'
```

Response:
```
{"MESH:D014867":
  {"id":
    {"identifier":"PUBCHEM.COMPOUND:22247451","label":"Hydron;hydroxide"},
     "equivalent_identifiers":[
      {"identifier":"PUBCHEM.COMPOUND:22247451","label":"Hydron;hydroxide"},
      {"identifier":"PUBCHEM.COMPOUND:962","label":"Water"},
      {"identifier":"CHEMBL.COMPOUND:CHEMBL1098659","label":"WATER"},
      {"identifier":"UNII:059QF0KO0R"},
      {"identifier":"CHEBI:15377","label":"water"},
      {"identifier":"DRUGBANK:DB09145"},
      {"identifier":"MESH:D014867","label":"Water"},
      {"identifier":"HMDB:HMDB0002111"},
      {"identifier":"KEGG.COMPOUND:C00001","label":"H2O"},
      {"identifier":"INCHIKEY:IKBQPNVYXHKVJS-LVZFUZTISA-N"}],
    "type":["biolink:ChemicalSubstance",
            "biolink:Entity", 
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity"]
  }
}
```
<!-- AS 2023-09-12: I don't think the /response endpoint exists in 1.3 anymore?
## TRAPI Interface

The endpoint above can be used to send individual identifiers to be normalized.  Additionally, the Node Normalizer can accept a TRAPI message at its `/response` endpoint.  It will then normalize each node in the Knowledge Graph portion of the TRAPI message, and update the results as well.

```
curl -X 'POST' \
  'https://nodenormalization-sri.renci.org/1.1/response' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"message": {
        "query_graph": {
            "nodes": {
                "n1": {
                    "id": "HGNC:11603",
                    "category": [
                        "biolink:Gene"
                    ]
                },
                "n2": {
                    "category": [
                        "biolink:Disease"
                    ]
                }
            },
            "edges": {
                "e1": {
                    "subject": "n1",
                    "object": "n2"
                }
            }
        },
        "knowledge_graph": {
            "nodes": {
                "HGNC:11603": {
                    "name": "TBX4",
                    "category": [
                        "biolink:Gene"
                    ]
                },
                "DOID:3083": {
                    "name": "chronic obstructive pulmonary disease",
                    "category": [
                        "biolink:Disease"
                    ]
                }
            },
            "edges": {
                "2d38345a-e9bf-4943-accb-dccba351dd04": {
                    "subject": "NCBIGene:9496",
                    "object": "DOID:3083",
                    "predicate": "biolink:related_to",
                    "relation": "RO:0003304"
                }
            }
        },
        "results": [
            {
                "node_bindings": {
                    "n1": [
                        {
                            "id": "HGNC:11603"
                        }
                    ],
                    "n2": [
                        {
                            "id": "DOID:3083"
                        }
                    ]
                },
                "edge_bindings": {
                    "e1": [
                        {
                            "id": "2d38345a-e9bf-4943-accb-dccba351dd04"
                        }
                    ]
                }
            }
        ]
    }
}'
```

Response:
```
{
   "logs" : null,
   "message" : {
      "knowledge_graph" : {
         "edges" : {
            "2d38345a-e9bf-4943-accb-dccba351dd04" : {
               "attributes" : null,
               "object" : "MONDO:0005002",
               "predicate" : "biolink:related_to",
               "relation" : "RO:0003304",
               "subject" : "NCBIGene:9496"
            }
         },
         "nodes" : {
            "MONDO:0005002" : {
               "attributes" : [
                  {
                     "name" : "same_as",
                     "source" : null,
                     "type" : "biolink:same_as",
                     "url" : null,
                     "value" : [
                        "MONDO:0005002",
                        "DOID:3083",
                        "EFO:0000341",
                        "UMLS:C0024117",
                        "MESH:D029424",
                        "NCIT:C3199",
                        "SNOMEDCT:13645005",
                        "HP:0006510"
                     ]
                  }
               ],
               "category" : [
                  "biolink:Disease",
                  "biolink:Disease",
                  "biolink:DiseaseOrPhenotypicFeature",
                  "biolink:BiologicalEntity",
                  "biolink:NamedThing",
                  "biolink:Entity"
               ],
               "name" : "chronic obstructive pulmonary disease"
            },
            "NCBIGene:9496" : {
               "attributes" : [
                  {
                     "name" : "same_as",
                     "source" : null,
                     "type" : "biolink:same_as",
                     "url" : null,
                     "value" : [
                        "NCBIGene:9496",
                        "ENSEMBL:ENSG00000121075",
                        "HGNC:11603",
                        "UniProtKB:P57082"
                     ]
                  }
               ],
               "category" : [
                  "biolink:Gene",
                  "biolink:Gene",
                  "biolink:GenomicEntity",
                  "biolink:MolecularEntity",
                  "biolink:BiologicalEntity",
                  "biolink:NamedThing",
                  "biolink:Entity"
               ],
               "name" : "TBX4"
            }
         }
      },
      "query_graph" : {
         "edges" : {
            "e1" : {
               "object" : "n2",
               "predicate" : null,
               "relation" : null,
               "subject" : "n1"
            }
         },
         "nodes" : {
            "n1" : {
               "category" : [
                  "biolink:Gene"
               ],
               "id" : "NCBIGene:9496",
               "is_set" : false
            },
            "n2" : {
               "category" : [
                  "biolink:Disease"
               ],
               "id" : null,
               "is_set" : false
            }
         }
      },
      "results" : [
         {
            "edge_bindings" : {
               "e1" : [
                  {
                     "id" : "2d38345a-e9bf-4943-accb-dccba351dd04"
                  }
               ]
            },
            "node_bindings" : {
               "n1" : [
                  {
                     "id" : "NCBIGene:9496"
                  }
               ],
               "n2" : [
                  {
                     "id" : "MONDO:0005002"
                  }
               ]
            }
         }
      ]
   },
   "status" : null
}
```
-->

## Further Usage Documentation

For examples of service usage, see the example [notebook](https://github.com/TranslatorSRI/NodeNormalization/tree/master/documentation/NodeNormalization.ipynb).


# Deployment

Nodenormalizer runs as a pair of docker containers, one running a redis-server, and one running the webserver.  Details for standing up these docker containers, loading them with data, and deploying them is found at the README file on the [github repository](https://github.com/TranslatorSRI/NodeNormalization)

## Issues

For reporting or reviewing issues related to Node Normalization, visit the [Github Issues](https://github.com/TranslatorSRI/NodeNormalization/issues).

# Links

* **Live Interface** https://nodenormalization-sri.renci.org/1.3/docs
* **Github Repository** https://github.com/TranslatorSRI/NodeNormalization
* **SmartAPI Registry** http://smart-api.info/registry?q=95b84739a360f89aff4ea1364c2ac242

<!--------------------------------------------------------------------------------------------------------------------->

# External Documentation

[Github README](https://github.com/TranslatorSRI/NodeNormalization/blob/master/README.md)

