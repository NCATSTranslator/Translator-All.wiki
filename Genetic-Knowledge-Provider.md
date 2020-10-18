# Description

A tool to curate genetic associations for complex diseases, interpret their biological effects, and make these data available to the Translator.

# Interfaces


<!-- List of interfaces ----------------------------------------------------------------------------------------------->

<!--
Each item must be one of:
- Reasoner API vX.X.X
- [SmartAPI]({url of the form https://smart-api.info/ui/*})
    - [Bespoke OpenAPI - should be SmartAPI Registered]({url to Swagger UI, ReDoc, or OpenAPI schema})
- [KGX-Formatted Knowledge Graph Files](https://kgx.readthedocs.io/en/latest/)
All three are not required, though at least one is recommended :)
-->

* Reasoner API: 
  * Predicate: https://translator.broadinstitute.org/genetics_data_provider/predicates
  * Query: https://translator.broadinstitute.org/genetics_data_provider/query

* Sample query POST input:
```
{
  "message": {
    "query_graph": {
      "edges": [
        {
          "id": "e00",
          "source_id": "n00",
          "target_id": "n01",
          "type": "associated"
        }
      ],
      "nodes": [
        {
          "curie": "NCBIGene:169026",
          "id": "n00",
          "type": "gene"
        },
        {
          "id": "n01",
          "type": "disease"
        }
      ]
    }
  }
}
```
