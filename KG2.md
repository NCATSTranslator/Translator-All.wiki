# RTX-KG2 Knowledge Provider Wiki Page
[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

_RTX-KG2 is a [Translator System](https://ncats.nih.gov/research/research-activities/translator) Knowledge Provider created/supported/maintained by [Team Expander Agent](https://github.com/NCATSTranslator/Translator-All/wiki/Expander-Agent). RTX-KG2 can answer Translator queries that are expressed in the JSON-based [Translator Reasoner API (TRAPI)](https://github.com/NCATSTranslator/ReasonerAPI) format, with query graphs that contain one node or two nodes connected by an edge (i.e., a "one-hop" query). RTX-KG2 is backed by the [RTX-KG2c knowledge graph](https://doi.org/10.1186/s12859-022-04932-3), which integrates dozens of upstream knowledge sources into a Biolink-compliant system hosted in a custom in-memory database called PloverDB. For technical information about the RTX-KG2c knowledge graph and how we build it, see the [RTX-KG2 build system GitHub project area](https://github.com/RTXteam/RTX-KG2). For more information about Plover, see the [PloverDB GitHub project area](https://github.com/RTXteam/PloverDB). RTX-KG2 is one of the KPs that is used by the Translator reasoning agent, **ARAX**. For more information about ARAX, see the [Expander Agent Wiki Page](https://github.com/NCATSTranslator/Translator-All/wiki/Expander-Agent).
For more information about Translator Knowledge Providers, see [this page (biothings.ncats.io)](https://biothings.ncats.io/)._

* _Technical User Guide to RTX-KG2 - (instructions should allow a reasonably-competent user to make a test query using a specific example, retrieve the results, then create their own query, with tips and common errors described – similar to https://github.com/NCATSTranslator/Relay/wiki/ARS-Query-Process)  For information on the RTX-KG2 API, see [the SmartAPI registry](https://smart-api.info/ui/a6b575139cfd429b0a87f825a625d036)_
* _Modes of Access (provide a link) - Reasoner API v.1.4, SmartAPI registry, KGX - formatted Knowledge Graph_
    * [the SmartAPI registry](https://smart-api.info/ui/a6b575139cfd429b0a87f825a625d036)
    * Translator KGE archive (coming soon)
    * Build your own RTX-KG2: [instructions here](https://github.com/RTXteam/RTX-KG2#how-to-build-rtx-kg2-from-its-upstream-sources)
* Issues using the RTX-KG2 KP should be logged in the [RTX-KG2 issue tracker](https://github.com/RTXteam/RTX-KG2/issues); please check the open issues first to see if your issue is already logged in the tracker.
* _How to build your own instance for NCATS Deployment pipeline_


**Use Cases**- 

* one-hop query:

```
cat <<EOF >onehop.json 
{
  "message":{
    "query_graph":{
      "nodes":{
        "n00":{
          "ids":["CHEMBL.COMPOUND:CHEMBL112"],
          "categories":[
            "biolink:Drug"
          ],
          "is_set":false
        },
        "n01":{
          "categories":[
            "biolink:Gene",
            "biolink:Protein"
          ],
          "is_set":false
        }
      },
      "edges":{
        "e00":{
          "predicates":[
            "biolink:interacts_with"
          ],
          "subject":"n00",
          "object":"n01",
          "exclude":false
        }
      }
    }
  }
}
EOF

curl -X POST \
     "https://kg2cploverdb.transltr.io/query" \
     -H  "accept: application/json" \
     -H  "Content-Type: application/json" \
     -d @onehop.json
```
should result in this response:
```
{
  "logs":[
    {
      "level":"INFO",
      "message":"kg2c: Converting qnode n00's 'ids' to equivalent ids we recognize",
      "timestamp":"Fri, 15 Nov 2024 21:11:02 GMT"
    },
    ...
  "message": {
    "knowledge_graph": {
      "edges": {
        "30759528": {
          "attributes":[
            {
              "attribute_source":"infores:rtx-kg2",
              "attribute_type_id":"biolink:knowledge_level",
              "value":"knowledge_assertion"
            },
            {
              "attribute_source":"infores:rtx-kg2",
              "attribute_type_id":"biolink:original_predicate",
              "description":"The IDs of the original RTX-KG2pre edge(s) corresponding to this edge prior to any synonymization or remapping.",
              "value":[
                "CHEMBL.COMPOUND:CHEMBL112---biolink:physically_interacts_with---None---None---None---CHEMBL.TARGET:CHEMBL2094253---identifiers_org_registry:chembl.compound"
              ],
              "value_type_id":"metatype:String"
            },
            {
              "attribute_source":"infores:rtx-kg2",
              "attribute_type_id":"biolink:agent_type",
              "value":"manual_agent"
            }
          ],
          "object":"CHEMBL.TARGET:CHEMBL4523964",
          "predicate":"biolink:physically_interacts_with",
          "sources":[
            {
              "resource_id":"infores:chembl",
              "resource_role":"primary_knowledge_source"
            },
            {
              "resource_id":"infores:rtx-kg2",
              "resource_role":"aggregator_knowledge_source",
              "upstream_resource_ids":[
                "infores:chembl"
              ]
            }
          ],
          "subject":"CHEBI:46195"
        },
        ...
```
(Several use cases and detailed curl commands to retrieve the results using the most current Translator standards (eg: TRAPI, biolink, Architecture Principles) (with any that are NOT using these standards marked as such) Please store these use cases in the NCATS Translator Testing Repo and provide a link to the use cases in this wiki page.)

**Knowledge Sources Accessed** - See the [FAQ entry "What data sources are used in KG2?"](https://github.com/RTXteam/RTX/tree/master/code/kg2#what-data-sources-are-used-in-kg2) for details.
* [Biolink model](https://biolink.github.io/biolink-model/)
* [ChEMBL](https://www.ebi.ac.uk/chembl/)
* [DGIdb](https://www.dgidb.org/)
* [DisGeNET](https://www.disgenet.org/)
* [DrugBank](https://go.drugbank.com)
* [DrugCentral](https://drugcentral.org/)
* [EFO](https://www.ebi.ac.uk/efo/)
* [Ensembl](https://ensembl.org)  (Ensembl Genes, for human)
* [Gene Ontology annotations](https://www.ebi.ac.uk/GOA/index) (from EBI)
* [HMDB](https://hmdb.ca)
* [IntAct](https://www.ebi.ac.uk/intact/)
* [Jensen Lab Diseases](https://diseases.jensenlab.org/)
* [KEGG](https://www.genome.jp/kegg/) (via API)
* [miRBase](https://mirbase.org)
* [NCBI Gene](https://www.ncbi.nlm.nih.gov/gene)
* [OBO Foundry ontologies](http://www.obofoundry.org/) 
  * BFO
  * CHEBI
  * GO-plus
  * RO
  * UBERON
  * FMA
  * DDANAT
  * CL
  * FOODON
  * EHDAA2
  * BSPO
  * HP
  * NBO
  * NCBI taxslim
  * PATO
  * MONDO
  * DOID
  * PR
  * INO
  * GENEPIO
  * MI
* [PathWhiz](https://smpdb.ca/pathwhiz)
* [Reactome](https://reactome.org)
* [repoDB](https://portal.dbmi.hms.harvard.edu/projects/repoDB/)
* [SemMedDB](https://skr3.nlm.nih.gov/SemMedDB/)
* [SMPDB](https://smpdb.ca)
* [TTD](http://db.idrblab.net/ttd/)
* [UMLS](https://www.nlm.nih.gov/research/umls/index.html) 
  * UMLS Semantic Types
  * ATC
  * CPT
  * DRUGBANK
  * FMA
  * GO
  * HCPCS
  * HCPT
  * HGNC
  * HL7
  * HPO
  * ICD10
  * ICD10AE
  * ICD10CM
  * ICD10PCS
  * ICD9CM
  * LNC
  * MDR
  * MED-RT
  * MEDLINEPLUS
  * MESH
  * NCBI
  * NCI
  * NDDF
  * NDFRT
  * OMIM
  * PDQ
  * PSY
  * RXNORM
  * SNOMEDCT
  * VANDF
* [UniChem](https://www.ebi.ac.uk/unichem/) (cross-references between Chebi, ChEMBL compound, DrugBank, HMDB, KEGG, and DrugCentral identifiers)
* [UniProtKB](https://www.uniprot.org/help/uniprotkb)

**Source Code** - (include links to your source code). See example below
* Example [python module](https://github.com/RTXteam/RTX/blob/master/code/ARAX/Examples/kg2_api_example.py) that queries the KG2 KP API

**External Documentation** (List of urls for documentation sites). See example below. 
* SmartAPI registry page for RTX-KG2: https://smart-api.info/ui/a6b575139cfd429b0a87f825a625d036
* Code for the build system for RTX-KG2pre: https://github.com/RTXteam/RTX-KG2
* Code for the build system for RTX-KG2c: https://github.com/RTXteam/RTX/tree/master/code/kg2c
* Code for Plover, used to deploy KG2 as a TRAPI API: https://github.com/RTXteam/PloverDB