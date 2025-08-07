<!-- Tool name as Page Title -------------------------------------------------------------------------------------------------------->

[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Overview

[Automat](https://robokop.renci.org/api-docs/docs/category/automat) was created by the [Ranking Agent](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/Ranking-Agent) team. Automat hosts a diverse set of knowledge sources, represented as knowledge graphs (KGs) and derived largely from curated data sources. 

<!-- Brief tool description ------------------------------------------------------------------------------------------->

Each knowledge source ingested into Automat is:

* Normalized using [Node Normalization](https://nodenormalization-sri.renci.org/docs) and [Edge Normalization](https://bl-lookup-sri.renci.org/docs).
* Loaded into its own independent Neo4j database, so that it can be independently updated and maintained.
* Exposed using the SRI's [Plater](https://github.com/TranslatorSRI/Plater) tool, which stands up the following interfaces automatically given the Neo4j database.

<!--------------------------------------------------------------------------------------------------------------------->

# Knowledge Sources

Descriptions of each Automat KG are provided below by way of links to GitHub webpages. Each description includes:

* a high-level overview of the knowledge source, including the types of edge assertions that are supported;
* a version number;
* a URL;
* a Neo4j endpoint; and
* counts of nodes and edges in the KG.

***
<!-- List of data sources consulted ----------------------------------------------------------------------------------->

<!--
Must be names/URLs from columns A and B here: https://docs.google.com/spreadsheets/d/1nK7v0cw_yJfnX3kLUNxsxQRTmPZ6vUf0/edit#gid=907193666
Add rows as necessary.
-->

* [ROBOKOP KG](https://robokop.renci.org/api-docs/docs/automat/robokop-kg)<a name="robokopkg"></a>
* [Alliance of Genome Resources](https://robokop.renci.org/api-docs/docs/automat/alliance-of-genome-resources-orthology)<a name="genome-alliance"></a>
* [CAM-KP](https://robokop.renci.org/api-docs/docs/automat/cam-provider-kg)<a name="cam-kp"></a>
* [CEBS](https://robokop.renci.org/api-docs/docs/automat/cebs)<a name="cebs"></a>
* [CTD](https://robokop.renci.org/api-docs/docs/automat/ctd)<a name="ctd"></a>
* [DrugCentral](https://robokop.renci.org/api-docs/docs/automat/drug-central)<a name="drugcentral"></a>
* FoodDB - Not yet available, see https://foodb.ca/ for additional information
* [GTEx](https://robokop.renci.org/api-docs/docs/automat/gt-ex)<a name="gtex"></a>
* [GtoPdb](https://robokop.renci.org/api-docs/docs/automat/gto-pdb)<a name="gtopdb"></a>
* [GWAS Catalog](https://robokop.renci.org/api-docs/docs/automat/gwas-catalog)<a name="gwascatalog"></a>
* [Hetio](https://robokop.renci.org/api-docs/docs/automat/hetionet)<a name="hetio"></a>
* [HGNC Gene Families](https://robokop.renci.org/api-docs/docs/automat/hgnc)<a name="hgnc"></a>
* [HMDB](https://robokop.renci.org/api-docs/docs/automat/hmdb)<a name="hmdb"></a>
* [Human GOA](https://robokop.renci.org/api-docs/docs/automat/human-goa)<a name="human-goa"></a>
* [ICEES](https://robokop.renci.org/api-docs/docs/automat/icees-kg)<a name="icees-kg"></a>
* [IntAct](https://robokop.renci.org/api-docs/docs/automat/int-act-molecular-interaction-database)<a name="intact"></a>
* [PANTHER](https://robokop.renci.org/api-docs/docs/automat/panther)<a name="panther"></a>
* [Pharos](https://robokop.renci.org/api-docs/docs/automat/pharos)<a name="pharos"></a>
* [RENCI SRI Reference KG](https://robokop.renci.org/api-docs/docs/automat/renci-sri-reference-kg)<a name="renci-sri-reference-kg"></a>
* [STRING DB](https://robokop.renci.org/api-docs/docs/automat/string)<a name="string-db"></a>
* [SRI Reference KG](https://robokop.renci.org/api-docs/docs/automat/renci-sri-reference-kg)<a name="sri-reference-kg"></a>
* [Text Mining Provider KG](https://robokop.renci.org/api-docs/docs/automat/text-mining-provider-kg)<a name="text-mining-provider-kg"></a>
* [Ubergraph](https://robokop.renci.org/api-docs/docs/automat/ubergraph)<a name="ubergraph"></a> *Also see , https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Ontology-Service 
* [Viral Proteome](https://robokop.renci.org/api-docs/docs/automat/viral-proteome)<a name="viral-proteome"></a>


<!--------------------------------------------------------------------------------------------------------------------->
# Interfaces

<!-- List of interfaces ----------------------------------------------------------------------------------------------->

* Reasoner API v1.4.0 query
* Reasoner API v1.4.0 overlay
* SmartAPI-style one-hop queries
* Neo4j Cypher via a HTTP POST

<!--------------------------------------------------------------------------------------------------------------------->

# Source Code

<!-- List of urls for repositories ------------------------------------------------------------------------------------>

* <https://github.com/TranslatorSRI/Plater>
* <https://github.com/ranking-agent/reasoner>
* <https://github.com/RENCI-AUTOMAT/>

<!--------------------------------------------------------------------------------------------------------------------->

# External Documentation



<!-- List of urls for documentation sites ----------------------------------------------------------------------------->


<!--------------------------------------------------------------------------------------------------------------------->
