[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

The Molecular Data Provider is known by the portmanteau, **MolePro**. We developed MolePro, a data provider of systems chemical biology knowledge, as part of the NCATS Biomedical Data Translator (“Translator”). MolePro aims to (1) integrate data sources in an unbiased way, and (2) provide a curated, unified framework for chemical entities to deepen our understanding of their effects on biological targets. MolePro exploits the broad access to powerful and diverse public chemical biology datasets, portals, and tools, to integrate information available for compounds and their protein targets, including similarity-based connections. We follow a stringent policy of avoiding expert bias that hampers innovation. Our process includes impartial data scouting, efficient architecture building, and scrupulous data provenance capturing, to create a unified framework for compounds and their targets that can suggest new compounds or new targets based on “guilt-by-association” inferences from large data corpora. We bring to the Translator project the chemical biology expertise that typically involves probe- or drug-discovery activities, flagging toxicity or other unwanted effects, and highlighting small-molecule mechanisms of action.

## Team Contact:

translator@broadinstitute.org

Vlado Dancik ([@vdancik](https://github.com/vdancik))

# Interfaces

### MolePro API
We have made MolePro's knowledge graph accessible to the scientific community via the API 
hosted on an NCATS Translator server, [MolePro API](https://molepro.transltr.io/molecular_data_provider/api)

as well as on a Broad Institute server:
https://translator.broadinstitute.org/molecular_data_provider/api

### Translator Reasoner API

MolePro communicates biomedical questions and answers using the standardized Translator Reasoner API (TRAPI). Adhering to the TRAPI standard, MolePro integrates the query graph, knowledge graph, and results into a single HTTP message. The MolePro knowledge graph, formatted in TRAPI messages, is available to the scientific community through an API hosted on an NCATS Translator server. You can access it here: [MolePro TRAPI API](https://molepro-trapi.transltr.io/molepro/trapi/v1.5/ui/).

as well as on a Broad Institute server:
https://translator.broadinstitute.org/molepro/trapi/v1.5/ui/

# Knowledge Sources
As a result of continuous data scouting and intricate data wrangling, MolePro's knowledge graph is built on information from more than two dozen knowledge sources:
* _BiGG Models_ http://bigg.ucsd.edu/
* _BigGIM_	http://biggim.ncats.io/api/
* _BindingDB_	https://www.bindingdb.org/
* _ChEBI_	https://www.ebi.ac.uk/chebi
* _ChemBank_	http://chembank.broadinstitute.org/
* _ChEMBL_ https://www.ebi.ac.uk/chembl/
* _CMAP_	https://clue.io/
* _CTD_         http://ctdbase.org/
* _CTRP_	http://portals.broadinstitute.org/ctrp/
* _DepMap_	https://depmap.org/portal/
* _DGIdb_	http://dgidb.org/	
* _DrugBank_	https://www.drugbank.ca/	
* _DrugCentral_	http://drugcentral.org/privacy	
* _Drug Repurposing Hub_	https://clue.io/repurposing
* _Gelinea_     https://github.com/broadinstitute/GeLiNEA
* _GtoPdb_	https://www.guidetopharmacology.org/
* _HGNC_        https://www.genenames.org	
* _HMDB_	https://www.hmdb.ca/	
* _Inxight:Drugs_	https://drugs.ncats.io/
* _Kinomescan_  https://lincs.hms.harvard.edu/kinomescan/
* _MSigDB_	https://www.gsea-msigdb.org/gsea/msigdb/index.jsp
* _PharmGKB_	https://www.pharmgkb.org/ 
* _Pharos_      https://pharos.nih.gov
* _ProbeMiner_  https://probeminer.icr.ac.uk/#/   
* _PubChem_ https://pubchem.ncbi.nlm.nih.gov/
* _RxNorm_	https://www.nlm.nih.gov/research/umls/rxnorm/index.html	
* _SIDER_	http://sideeffects.embl.de/
* _STITCH_	http://stitch.embl.de	
* _STRING_	https://string-db.org/		
	

For additional details about ingested data source see [Catalog of MolePro knowledge sources](https://translator.broadinstitute.org/molecular_data_provider/transformers) (JSON formatted output).

# Source Code

[![MolePro](https://img.shields.io/github/stars/broadinstitute/molecular-data-provider?label=molecular-data-provider&style=social)](https://github.com/broadinstitute/molecular-data-provider)

# External Documentation

[Additional MolePro documentation in GitHub](https://github.com/broadinstitute/molecular-data-provider)
