[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

## ARAGORN Knowledge Provider Wiki Page

### Autonomous Relay Agent for Generation Of Ranked Networks (ARAGORN)

A tool to query Knowledge Providers (KPs) and synthesize highly ranked answers relevant to user-specified questions.

* Operates in a federated knowledge environment.
* Bridges the precision mismatch between data specificity in KPs and more abstract levels of user queries.
* Generalizes answer ranking.
* Normalizes data to use preferred and equivalent identifiers.  

The ARAGORN tool relies on a number of external services to perform a standardized ranking of a user-specified question.

 - Answer Coalesce - Accepts a query containing answers and returns the same format with answers that have been coalesced by property, graph and/or ontology analysis.
 - ARAGORN Ranker - Accepts a query and provides Omnicorp overlays, score and weight-correctness rankings.
 - Node normalization - Accepts a query and provides the preferred CURIE and equivalent identifiers for data in the query.
 - Strider - Accepts a query and provides knowledge-provider querying, answer generating and ranking module.

### Team Contact:

Patrick Wang ( patrick@covar.com )

TODO: Disclose more team members?

## ARAGORN Tool Description

This tool performs a ranking operation which relies on data from numerous ARAGORN agent services. The services are called in the following order, each passing their output to the next service as an input:

_```Strider -> (optional) Answer Coalesce (graph, ontology and proerty) -> Node normalization -> One (or all) of the ARAGORN Ranker services (omnicorp overlay, score or weight correctness) -> final output.```_

TODO: Strider offers?

Answer coalesce offers coalescence operations that include processing by property, graph or ontology. ARAGORN defaults to the graph operation but also allows the user to select any single method or all coalescence types.

Node normalization is done after answer coalescence and prior to calling ARAGORN ranker services. The normalization operation insures that preferred identifiers and equivalent identifiers are declared for each node. 

ARAGORN ranker offers three types of ranking operations that include processing by Omnicorp overlay, score or weight correctness. ARAGORN by default calls on all 3 of these operations where the output of one ranking operation is fed into the next. 

## Technical user guide

Using the ARAGORN service requires that you submit your query in a TRAPI formatted query graph (JSON) request.

TODO: More details on how it works?

TODO: How it is installed? Must update the ARAGORN code readme.md to comprehensively reflect installation procedures.

TODO: link to installation readme in ARAGORN code repo.

#### Steps to create your own query
The creation of a ARAGORN starts with conceptually defining two entities or concepts that may share an interesting relationship.

The process is as follows:

  * Specify a CURIE (a Compact URI such as MONDO:0004979) that has a category (e.g. biolink:Disease).
  * Specify a Concept (a biolink entity such as biolink:ChemicalSubstance) that will be associated to the CURIE.
  * Specify a biolink predicate to discover links between the CURIE and Concept (e.g. biolink:correlated_with, etc).
  * Create a TRAPI compliant query graph (JSON format) that declares the parameters noted above.

This example shows the resultant a TRAPI query message (JSON) that uses the example entities shown above.

```
{
   "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "id": "MONDO:0004979",
          "category": "biolink:Disease"
        },
        "n1": {
          "category": "biolink:ChemicalSubstance"
        }
      },
      "edges": {
        "e01": {
          "subject": "n0",
          "object": "n1",
          "predicate": "biolink:correlated_with"
        }
      }
    }
  } 
}
```
#### How to submit your query and get results
The ARAGORN user interface accepts a TRAPI compliant message query. For more information on the TRAPI standard please refer to https://github.com/NCATSTranslator/ReasonerAPI.git. 

When one has a properly formatted TRAPI question graph the next step is to submit it to ARAGORN.

There are two ways to do this:
 1.) Use the ARAGORN website, a SmartAPI web based tool to submit your TRAPI query, or 
 2.) Use curl, a command line tool to post messages to a URL.

1.) To start, please direct your browser to the ARAGORN website located at: https://aragorn.renci.org/docs

Then:
* Select the ARAGORN "Post" (/query) button on the page. 
* Select the "try it out" button.
* Select an "Answer coalesce type" from the drop down.
* Type (or cut/paste) your TRAPI question graph JSON into the request text area.
* Finally, select the "Execute" button.

In the sections below the submission area on the web page you will see an area for a "Successful response" or "Validation error" messages.

2.) Use the curl command line executable and post your TRAPI message.

Example: curl -d @query.json https://aragorn.renci.org/query

In this example the TRAPI JSON is assumed to be in the query.json file and posts it to the ARAGORN web service.

#### Tips and common errors
Receiving a message of "Not a valid Translator query" from ARAGORN indicates a problem with the query graph failing validation. This is likely due to the query_graph not being wrapped in a "message" element

Receiving a 500 server error typically indicates an invalid JSON being sent as the query graph. JSONs can be validated easily here: https://jsonlint.com/

## Issue support
To declare an issue with this software: 
* Please browse to: https://github.com/ranking-agent/aragorn/issues. 
* Create a new issue by selecting the "New issue" button.
* Populate the form displayed. Please enter a concise description of the issue. Include test data if available.

## TODO: TRAPI link
TODO: Include preface here.

* TODO: What exactly is expected here?

## Smart API Registry link
The Smart-API open API specification and registration can be found at: http://smart-api.info/registry?q=ddd4fdce05c3e1b7b4499c80b8e3fb00
  
## How to build a ARAGORN instance for a NCATS Deployment pipeline
TODO: Include preface here.

* Perhaps a link to https://github.com/ranking-agent/aragorn.git that has the installation steps?
  note that the ARAGORN repo readme would have to be updated to include those steps.
  
## TODO: Use cases
TODO: Include preface here.
TODO: How is this different from the "Steps to create your own query" above? Is it just more TRAPI examples that do interesting things?
TODO: Is this just a list of more interesting queries or showcasing different approaches for discovering interesting things? 

## Supporting APIs
Below you will find the external web services that are used within the ARAGORN tool.

* Answer Coalescence: https://answercoalesce.renci.org/apidocs/
* ARAGORN ranking Services: https://aragorn-ranker.renci.org/docs
* Strider: http://robokop.renci.org:5781/docs
* Node normalization: https://nodenormalization-sri.renci.org/docs

## Knowledge Providers Accessed
Below is a list of knowledge providers accessed by ARAGORN and supporting web services.

* Genetic Knowledge Provider
* Molecular Data Provider
* Service Provider
* Exposure Provider
* Automat
* Data normalization services

## Source Code
Below you will find references that detail the standards, web services and supporting tools that are part of ARAGORN 

* Answer Coalescence: https://github.com/ranking-agent/AnswerCoalesce
* ARAGORN: https://github.com/ranking-agent/aragorn
* KP Registry: https://github.com/ranking-agent/kp_registry
* Node normalization: https://github.com/TranslatorSRI/NodeNormalization 
* Ranker: https://github.com/ranking-agent/aragorn-ranker
* Reasoner (TRAPI->cypher transpiler): https://github.com/ranking-agent/reasoner
* ReasonerStdAPI Message Jupyter Notebook visualizer: https://github.com/ranking-agent/gamma-viewer
* Strider: https://github.com/ranking-agent/strider

## External Documentation
TODO: Verify these are still applicable and correct. Add more when discovered.

The listings below direct you to some ancillary documentation on the services used by ARAGORN.

* Answer Coalescence:
  * https://github.com/ranking-agent/AnswerCoalesce/blob/master/documentation/AnswerCoalescence.ipynb

* ARAGORN-ranker
  * https://
    
* Node normalization
  * https://github.com/NCATSTranslator/Translator-All/wiki/Node-Normalizer
    
* Ecosystem Usage:
  * https://github.com/ranking-agent/robogallery

