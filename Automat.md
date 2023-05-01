<!-- Tool name as Page Title -------------------------------------------------------------------------------------------------------->

[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

Automat is a set of KP's created by the [Ranking Agent](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/Ranking-Agent) team.

<!-- Brief tool description ------------------------------------------------------------------------------------------->

Each knowledge source ingested into automat is 
* Normalized using [Node Normalization](https://nodenormalization-sri.renci.org/docs) and [Edge Normalization](https://bl-lookup-sri.renci.org/docs).
* Loaded into its own independent neo4j, so that it can be independently updated and maintained.
* Exposed using the SRI's [Plater](https://github.com/TranslatorSRI/Plater) tool, which stands up the following interfaces automatically given the neo4j.

<!--------------------------------------------------------------------------------------------------------------------->

# Interfaces

<!-- List of interfaces ----------------------------------------------------------------------------------------------->

* Reasoner API v1.4.0 query
* Reasoner API v1.4.0 overlay
* SmartAPI-style one-hop queries
* Neo4j Cypher via a HTTP POST

<!--------------------------------------------------------------------------------------------------------------------->

# Knowledge Sources

<!-- List of data sources consulted ----------------------------------------------------------------------------------->

<!--
Must be names/URLs from columns A and B here: https://docs.google.com/spreadsheets/d/1nK7v0cw_yJfnX3kLUNxsxQRTmPZ6vUf0/edit#gid=907193666
Add rows as necessary.
-->

* [ROBOKOP KG (Knowledge Graph)](https://automat.renci.org/#/robokopkg)<a name="robokopkg"></a>
* [Alliance of Genome Resources](https://automat.renci.org/#/genome-alliance)<a name="genome-alliance"></a>
* [CAM-KP](https://automat.renci.org/#/cam-kp)<a name="cam-kp"></a>
* [CTD](https://automat.renci.org/#/ctd)<a name="ctd"></a>
* [DrugCentral](https://automat.renci.org/#/drugcentral)<a name="drugcentral"></a>
* [GTEx](https://automat.renci.org/#/gtex)<a name="gtex"></a>
* [GtoPdb](https://automat.renci.org/#/gtopdb)<a name="gtopdb"></a>
* [GWAS Catalog](https://automat.renci.org/#/gwascatalog)<a name="gwascatalog"></a>
* [Hetio](https://automat.renci.org/#/hetio)<a name="hetio"></a>
* [HGNC Gene Families](https://automat.renci.org/#/hgnc)<a name="hgnc"></a>
* [HMDB](https://automat.renci.org/#/hmdb)<a name="hmdb"></a>
* [GOA Gene Annotations](https://automat.renci.org/#/human-goa)<a name="human-goa"></a>
* [ICEES (Integrated Clinical and Environmental Exposures Service)](https://automat.renci.org/#/icees-kg)<a name="icees-kg"></a>
* [EBI IntAct](https://automat.renci.org/#/intact)<a name="intact"></a>
* [Panther Gene Families](https://automat.renci.org/#/panther)<a name="panther"></a>
* [Pharos](https://automat.renci.org/#/pharos)<a name="pharos"></a>
* [MonarchAPI](https://automat.renci.org/#/biolink)<a name="biolink"></a>
* [STRING DB](https://automat.renci.org/#/string-db)<a name="string-db"></a>
* [SRI Reference KG](https://automat.renci.org/#/sri-reference-kg)<a name="sri-reference-kg"></a>
* [UberGraph](https://automat.renci.org/#/ubergraph)<a name="ubergraph"></a>
* [UberGraph Nonredundant](https://automat.renci.org/#/ubergraph-nonredundant)<a name="ubergraph-nonredundant"></a>
* [UniProt Viral Proteome](https://automat.renci.org/#/viral-proteome)<a name="viral-proteome"></a>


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
