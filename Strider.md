**Original Source:** Strider

**Description:** Strider is a sub-service of the ARAGORN ARA that implements the [Translator Reasoner API (TRAPI)](https://github.com/NCATSTranslator/ReasonerAPI#readme). It is the KP-querying, result-assembling module of ARAGORN. Strider is developed by the Ranking Agent team.

* Documentation about running and deploying Strider is on [GitHub](https://github.com/ranking-agent/strider)
* To contribute to Strider, see the [guidelines](https://github.com/ranking-agent/strider/blob/master/CONTRIBUTING.md).
* To experiment with Strider, see the [Swagger UI](https://strider.renci.org/docs)

## Using Strider

Clients should POST a TRAPI Request to the /query or /asyncquery Strider endpoints. When a query graph is provided, Strider will consult KPs to fill in the knowledge graph and construct (complete) results. It will return a TRAPI Response.

### Knowledge providers accessed:
[KPs](https://strider.renci.org/kps)

### URLs:
Source Code: [GitHub](https://github.com/ranking-agent/strider)\
External Documentation: [Swagger UI](https://strider.renci.org/docs)

