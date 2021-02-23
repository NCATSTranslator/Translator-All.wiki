[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

A tool to curate genetic associations for complex diseases, interpret their biological effects, and make these data available to the Translator.

## Team Contact: Marc Duby, mduby@broadinstitute.org

# Interfaces

## Translator Reasoner API

[server](https://translator.broadinstitute.org/genetics_provider/trapi/v1.0)

### Sample query POST input

```
{
    "message": {
        "query_graph": {
            "edges": {
                "e00": {
                    "subject": "n00",
                    "object": "n01",
                    "predicate": "biolink:gene_associated_with_condition"
                }
            },
            "nodes": {
                "n00": {
                    "id": "NCBIGene:1803",
                    "category": "biolink:Gene"
                },
                "n01": {
                    "category": "biolink:Disease"
                }
            }
        }
    }
}```

# Knowledge Sources

Aggregated pValue calculations based on a combination of the 
[datasets listed](https://hugeamp.org:8000/datasets.html)

# Source Code

[![Genetic Knowledge Provider](https://img.shields.io/github/stars/broadinstitute/genetics-kp-dev?label=genetics-kp-dev&style=social)](https://github.com/broadinstitute/genetics-kp-dev)
