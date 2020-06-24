A tool to curate genetic associations for complex diseases, interpret their biological effects, and make these data available to the Translator.


[![Genetic Knowledge Provider](https://img.shields.io/github/stars/broadinstitute/genetics-kp-dev?label=genetics-kp-dev&style=social)](https://github.com/broadinstitute/genetics-kp-dev)

##### Access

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