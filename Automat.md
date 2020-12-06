<!-- Tool name as Page Title -------------------------------------------------------------------------------------------------------->

[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

Automat is a set of KP's created by the [Ranking Agent](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki/Ranking-Agent) team.

<!-- Brief tool description ------------------------------------------------------------------------------------------->

Each knowledge source ingested into automat is 
* Normalized using [Node Normalization](https://nodenormalization-sri.renci.org/apidocs/) and [Edge Normalization](https://edgenormalization-sri.renci.org/apidocs/).
* Loaded into its own independent neo4j, so that it can be independently updated and maintained.
* Exposed using the SRI's [Plater](https://github.com/TranslatorSRI/Plater) tool, which stands up the following interfaces automatically given the neo4j.

<!--------------------------------------------------------------------------------------------------------------------->

# Interfaces

<!-- List of interfaces ----------------------------------------------------------------------------------------------->

* Reasoner API v0.9.2 query
* Reasoner API v0.9.2 overlay
* SmartAPI-style one-hop queries
* Cypher via a HTTP POST.

<!--------------------------------------------------------------------------------------------------------------------->

# Knowledge Sources

<!-- List of data sources consulted ----------------------------------------------------------------------------------->

<!--
Must be names/URLs from columns A and B here: https://docs.google.com/spreadsheets/d/1nK7v0cw_yJfnX3kLUNxsxQRTmPZ6vUf0/edit#gid=907193666
Add rows as necessary.
-->

* [Chemical Normalization](https://automat.renci.org/#/chemical-normalization): Constructed by the Ranking-agent team to enable answers that can traverse similar chemicals.
* [KEGG](https://automat.renci.org/#/kegg)
* [HMDB](https://automat.renci.org/#/hmdb)
* [GOA Gene Annotations](https://automat.renci.org/#/human-goa)
* [Pharos](https://automat.renci.org/#/pharos)
* [Mychem](https://automat.renci.org/#/mychem) Specifically Aeolus and drugbank
* [CTD](https://automat.renci.org/#/ctd)
* [Covid Phenotypes](https://automat.renci.org/#/covid-phenotypes): A hand curated list of covid phenotypes
* [Covid-19 Scibite](https://automat.renci.org/#/cord19-scibite): Literature co-occurence based on the NER of Cord19 from SciBite.
* [Covid-19 Scigraph](https://automat.renci.org/#/cord19-scigraph): Literature co-occurence of covid with other topics in the Cord19 paper set.
* [gtopdb](https://automat.renci.org/#/gtopdb)
* [hetio](https://automat.renci.org/#/hetio)
* [MonarchAPI](https://automat.renci.org/#/biolink)
* [UberonGraph](https://automat.renci.org/#/uberongraph)
* [TextMiningKP](https://automat.renci.org/#/textminingkp)
* [HGNC Gene Families](https://automat.renci.org/#/hgnc)
* [UniProt Viral Proteome](https://automat.renci.org/#/viral-proteome)
* [Panther Gene Families](https://automat.renci.org/#/panther)
* [Chembio] (https://automat.renci.org/#/chembio)
* [FooDB](https://automat.renci.org/#/foodb)
* [EBI IntAct](https://automat.renci.org/#/intact)
* [GTEx](https://automat.renci.org/#/gtex)

<!--------------------------------------------------------------------------------------------------------------------->

# Source Code



<!-- List of urls for repositories ------------------------------------------------------------------------------------>

* <https://github.com/TranslatorSRI/Plater>
* <https://github.com/ranking-agent/reasoner>
* <https://github.com/RENCI-AUTOMAT/>

<!--------------------------------------------------------------------------------------------------------------------->

# External Documentation



<!-- List of urls for documentation sites ----------------------------------------------------------------------------->

* <https://reasoner-validator.readthedocs.io/en/latest/>

<!--------------------------------------------------------------------------------------------------------------------->
