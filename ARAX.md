## Template below serves as a guide for ARA tools

[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

**Expander Agent Tool Description** - ARAX is an Expander Agent tool. View [this page](https://github.com/NCATSTranslator/Translator-All/wiki/Expander-Agent) for other Team Expander Agent resources. ARAX is an automated reasoning agent that exposes the following features:

* Accepts queries via TRAPI (Translator API) format that triggers automated answering and ranking.
* Accepts queries using ARAXi: a domain-specific language that allows users more fine-grained control on what algorithms are utilized and how when asking their questions.
* Integrated with numerous Knowledge Sources and Knowledge Providers, with automatic (or optionally, manual) specification of what sources and providers are utilized. 

* Technical User Guide to ARAX
There are two main modes for interacting with ARAX: the first is via posting TRAPI messages to the ARAX [API](https://arax.ncats.io/api/arax/v1.0/ui/). Examples of doing this are included [here](https://github.com/RTXteam/RTX/tree/master/code/ARAX/Examples).

The second way to interact with ARAX is via the [GUI](https://arax.ncats.io/). There, you will see four different query types:
1. You can build a query graph by clicking on this icon: ![](https://www.dropbox.com/s/uhe2qtqyzei1aw7/graph.PNG?raw=1)
2. You can enter the value of the `query_graph` element in a TRAPI message (circumventing the need to manually POST TRAPI queries) by clicking on this icon: ![](https://www.dropbox.com/s/3gw48t4fp5ty33s/JSON.PNG?raw=1)
3. You can enter ARAXi domain specific language commands by clicking on this icon: ![](https://www.dropbox.com/s/khh6whk095vg63c/DSL.PNG?raw=1)
4. You can enter an ARS PK ID (to pull results from the Automated Reasoning System) after clicking on this icon: ![](https://www.dropbox.com/s/ob7ozbxtilpse6o/ID.PNG?raw=1)

No matter which method is used, after submitting a query, the results can be viewed via the links on the left vertical bar under *output*: ![](https://www.dropbox.com/s/1gzovgivoszikym/Output.PNG?raw=1).

If you want to look up an identifier for a specific natural language term, please use the _Synonyms_ link under the *Tools* section of the left vertical bar: ![](https://www.dropbox.com/s/r4a58wg3v3i9imk/Syn.PNG?raw=1)


 - (instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process)
* Guide for user on how to open an issue and find current issues to avoid duplicate issues
* TRAPI link
* Smart API Registry link
* How to build your own instance for NCATS Deployment pipeline



(include a few sentences describing your tool, a high level explanation of what is this tool used for, link to modes of access which will give the metadata about the resource, and a how-to guide for the tools.) See example below. 

_Sagan - is a XXX Agent tool. Click [here](https://github.com/NCATSTranslator/Translator-All/wiki) to view the XXX Agent team page to view other tools._
_Sagan is a citizen of distant epochs, hearts of the stars gathered by gravity how far away hearts of the stars are creatures of the cosmos and billions upon billions upon billions upon billions upon billions upon billions upon billions._

* Technical User Guide to Sagan - (instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process)
* Guide for user on how to open an issue and find current issues to avoid duplicate issues
* TRAPI link
* Smart API Registry link
* How to build your own instance for NCATS Deployment pipeline

**_Use Cases_** - (Several use cases and detailed curl commands to retrieve the results using the most current Translator standards (eg TRAPI, biolink, 
Architecture Principles,  etc) (with any that are NOT using these standards marked as such) Please store these use cases in the NCATS Translator Testing Repo and provide a link to the use cases in this wiki page.)
* _Link_
* _Link_

**_Knowledge Providers Accessed_** - (List the KPs that you are integrated with). See example below.
* _Genetics Provider_
* _Molecular Provider_

**_Source Code_** - (include links to your source code). See example below
* _Jupyter notebook_
* _Code file_

**_External Documentation_** (List of urls for documentation sites). See example below. 
* _https://www.imdb.com/title/tt0484244/_
