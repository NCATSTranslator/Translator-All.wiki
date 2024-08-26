**Original Source:** Knowledge Collaboratory KP

**Description:** The Knowledge Collaboratory KP allows users to publish and query Translator compliant claims, such as clinical drug indications and off-label drug uses, in the Nanopublications network. The Knowledge Collaboratory includes: 
- A [Translator Reasoner API](https://api.collaboratory.semanticscience.org/) to query the published claim
- A web UI, the [Nanobench](https://github.com/vemonet/nanobench), to publish Translator-compliant claims to the [Nanopublications network](http://nanopub.org/wordpress/), such as drug indications with their medical context.
- Experimental: retrieve data from the Nanopublications network as `KGX` dumps

**Data sources**
- The [Nanopublications network](http://nanopub.org/wordpress/) to store and query claims for the Knowledge Collaboratory
  - Currently includes data signed and published in the Nanopublications network, including:
    - Drug actions with their medical context
    - Drug-disease associations claims

**Technical User Guide**
**[The Knowledge Collaboratory API](https://api.collaboratory.semanticscience.org/)** is maintained by the Clinical Data Knowledge Provider
* Issues can be consulted and created in the `knowledge-collaboratory-api` GitHub repository: https://github.com/MaastrichtU-IDS/knowledge-collaboratory-api/issues
* You can easily deploy your own instance using the Docker image and `docker-compose.yml` provided, instructions can be found in the [README.md](https://github.com/MaastrichtU-IDS/knowledge-collaboratory-api#start-with-docker-).

<!-- instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process) -->

**Mode of Access**
* Translator Reasoner API, registered as a [SmartAPI](http://knowledge-collaboratory.smart-api.info)
  * Bespoke [OpenAPI](https://api.collaboratory.semanticscience.org) at [https://api.collaboratory.semanticscience.org](https://api.collaboratory.semanticscience.org)

<!-- Several use cases and detailed curl commands to retrieve the results using the most current Translator standards (eg: TRAPI, biolink, Architecture Principles) (with any that are NOT using these standards marked as such) Please store these use cases in the NCATS Translator Testing Repo and provide a link to the use cases in this wiki page.) -->

**Knowledge Sources Accessed**
* The [Nanopublications network](http://nanopub.org/wordpress/) to store and query claims for the Knowledge Collaboratory
* [SRI Name Resolution API](https://name-resolution-sri.renci.org/docs) to suggests relevant identifiers when a user publish a claim using the Knowledge Collaboratory web UI.

**Source Code**
* Knowledge Collaboratory: [https://github.com/MaastrichtU-IDS/knowledge-collaboratory](https://github.com/MaastrichtU-IDS/knowledge-collaboratory)
* Knowledge Collaboratory API: [https://github.com/MaastrichtU-IDS/knowledge-collaboratory-api](https://github.com/MaastrichtU-IDS/knowledge-collaboratory-api)

**External Documentation**
* The testing process is described at https://github.com/MaastrichtU-IDS/knowledge-collaboratory-api/blob/master/TESTING.md
* Documentation to contribute: https://github.com/MaastrichtU-IDS/knowledge-collaboratory-api/blob/master/CONTRIBUTING.md

**Contact**
* Michel Dumontier