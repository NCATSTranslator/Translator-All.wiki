[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

A tool to curate genetic associations for complex diseases, interpret their biological effects, and make these data available to the Translator.

**Team Description** - (include a few sentences describing your team). See example below.

_The XXX Team_ - Handshake crowdfunding deployment startup hackathon customer long tail entrepreneur partner network pivot scrum project leverage. Android prototype startup branding growth hacking rockstar. Leverage technology founders iPad value proposition learning curve term sheet strategy product management.

**_Team Members_** - (include your team members, and who to contact with questions)
* _Member 1 - contact with questions_
* _Member 2_
* _Member 3_

**_Team Tools_** - (List all tools supported/maintained/created by this team. Each item must be a link within this wiki that takes the user to the tool page that includes a high level explanation what is this tool used for, link to SmartAPI registration which will give the metadata about the resource, and a how-to guide for the tools.) See example below.
* _TIARA (provide a link to the tool wiki page) - a 3-tiered crown worn by the pope, a decorative jeweled or flowered headband or semicircle for formal wear by women._
* _MyKP (provide a link to the tool wiki page) - Handshake crowdfunding deployment startup hackathon customer long tail entrepreneur partner network pivot scrum project leverage. Android prototype startup branding growth hacking rockstar. Leverage technology founders iPad value proposition learning curve term sheet strategy product management_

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