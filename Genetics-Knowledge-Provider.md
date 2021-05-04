[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

**Team Description**

The Genetics Provider Team is composed of members from the Broad Institute's Flannick Lab. The lab's focus is on genetic association studies, teasing out signals from statistical analysis of population genetic studies. The Genetics KP REST server data includes gene to disease correlation measures, as well as the results of applying quatitative in solico methods such as the Richards and McArthy algorithms to leverage multiple datasets.

**_Team Members_**
* Jason Flannick - Principal Investigator and Team Lead
* Noel Burt -  Director, Operations and Development, Knowledge Portals
* Marc Duby (mduby@broadinstitute.org) - Principal Software Engineer - (_contact with questions_)
* Ryan Koesterer - Senior Computational Analyst
* Maria Costanzo - Manager, Knowledge Portals

**_Team Tools_** - (List all tools supported/maintained/created by this team. Each item must be a link within this wiki that takes the user to the tool page that includes a high level explanation what is this tool used for, link to SmartAPI registration which will give the metadata about the resource, and a how-to guide for the tools.) See example below.
* [Genetics KP](https://smart-api.info/ui/99592dd5fc3a69d3ed27692f3f278e47): A tool to curate genetic associations for complex diseases, interpret their biological effects, and make these data available to the Translator project through the Translator API (trapi).

# Interfaces

## Translator Reasoner API

https://translator.broadinstitute.org/genetics_provider/trapi/v1.0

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
}
```

# Knowledge Sources

Aggregated pValue calculations based on a combination of the 
[datasets listed](https://hugeamp.org:8000/datasets.html)

# Source Code

https://github.com/broadinstitute/genetics-kp-dev