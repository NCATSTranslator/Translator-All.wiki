## ARAGORN Knowledge Provider Wiki Page

### Autonomous Relay Agent for Generation Of Ranked Networks (ARAGORN)

A tool to query Knowledge Providers (KPs) and synthesize highly ranked answers relevant to user-specified questions

* Operates in a federated knowledge environment.
* Bridge the precision mismatch between data specificity in KPs and more abstract level of user queries.
* Generalizes answer ranking.

TODO: Add more details here. include how other KPs (strider, answer coalesce, aragorn-ranker) are used.

### Team Contact:

Patrick Wang ( patrick@covar.com )

TODO: Disclose more team members?

## ARAGORN Tool Description

This tool performs a query operation which compiles data from numerous ARAGORN agent services. The services are called in the following order, each passing their output to the next service as an input:

```_Strider -> (optional) Answer Coalesce -> ARAGORN-Ranker:omnicorp overlay -> ARAGORN-Ranker:weight correctness -> ARAGORN-Ranker:score_```

TODO: Include a few sentences providing more details on this tool.
TODO: Mention the process: 

## Technical user guide

Using the ARAGORN service requires that you submit your query in a TRAPI formatted query graph (JSON) request.

TODO: Need more points here.

#### Steps to create your own query
The creation of a ARAGORN starts with conceptually defining two entities or concepts that may share an interesting relationship.

The process follows:

  * Specify a CURIE (a Compact URI such as MONDO:0004979) that has a category (e.g. biolink:Disease).
  * Specify a Concept (a biolink entity such as biolink:ChemicalSubstance) that will be associated to the CURIE.
  * Specify a biolink predicate to discover links between the CURIE and Concept (e.g. biolink:correlated_with, etc).
  * Create a TRAPI query graph (JSON format) that declares the afore mentioned parameters.

This example shows the resultant a TRAPI query graph message (JSON) that uses the example entities shown above.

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
#### TODO: How to submit your query and get results
TODO: Include preface here.

When one has a properly formatted TRAPI question graph the next step is to submit it to ARAGORN.

Please point your browser to: https://aragorn.renci.org/docs

Then:
* Select the ARAGORN "Post" (/query) button on the page. 
* Select the "try it out" button.
* Select the "Answer coalesce type" from the pulldown.
* Type or cut/paste your TRAPI question graph JSON into the request boy text area.
* Finally, select the "Execute" button.

In the sections below the submission area on the web page you will see an area for a "Successful response" or "Validation error" messages.

#### TODO: Tips and common errors
TODO: Include preface here.

## Issue support
TODO: Include preface here.

To declare an issue: 
* Please browse to: https://github.com/ranking-agent/aragorn/issues. 
* Create a new issue by selecting the "New issue" button.
* Populate the form displayed. Please enter a concise description of the issue. Include test data if available.

## TRAPI link
TODO: Include preface here.

* TODO: What exactly are they expecting here?

## Smart API Registry link
TODO: Include preface here.

* http://smart-api.info/registry?q=ddd4fdce05c3e1b7b4499c80b8e3fb00
  
## How to build a ARAGORN instance for a NCATS Deployment pipeline
TODO: Include preface here.

* Perhaps a link to https://github.com/ranking-agent/aragorn.git that has the installation steps?
  note that the ARAGORN repo readme would have to be updated to include those steps.
  
## Use cases
TODO: Include preface here.
TODO: how is this different from the "Steps to create your own query" above? 
TODO: Is this just a list of more interesting queries or showcasing different approaches for discovering interesting things? 

## Supporting APIs
TODO: Include preface here.

* Answer Coalescence: https://answercoalesce.renci.org/apidocs/
* Question Augmentation: https://questionaugmentation.renci.org/apidocs
* Ranking Services: https://aragorn-ranker.renci.org/docs
* Strider: http://robokop.renci.org:5781/docs

## Knowledge Providers Accessed
TODO: Include preface here.

* Genetic Knowledge Provider
* Molecular Data Provider
* Service Provider
* Exposure Provider
* Automat

## Source Code
TODO: Include preface here.

* Answer Coalescence: https://github.com/ranking-agent/AnswerCoalesce
* ARAGORN: https://github.com/ranking-agent/aragorn
* KP Registry: https://github.com/ranking-agent/kp_registry
* Question Augmentation: https://github.com/ranking-agent/QuestionRewrite
* Ranker: https://github.com/ranking-agent/aragorn-ranker
* Reasoner (TRAPI->cypher transpiler): https://github.com/ranking-agent/reasoner
* ReasonerStdAPI Message Jupyter Notebook visualizer: https://github.com/ranking-agent/gamma-viewer
* Strider: https://github.com/ranking-agent/strider

## External Documentation
TODO: Verify these are applicable and correct.

* Question Augmentation:
  * https://github.com/ranking-agent/QuestionRewrite/blob/master/documentation/QuestionAugmentationSimilarity_strider.ipynb
  * https://github.com/ranking-agent/QuestionRewrite/blob/master/documentation/QuestionAugmentationEdges.ipynb

* Answer Coalescence:
        https://github.com/ranking-agent/AnswerCoalesce/blob/master/documentation/AnswerCoalescence.ipynb

* Ecosystem Usage:
        https://github.com/ranking-agent/robogallery

