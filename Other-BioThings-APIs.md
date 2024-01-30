# Overview

Multiple BioThings APIs are created and maintained by the [Service Provider team](https://github.com/NCATSTranslator/Translator-All/wiki/Service-Provider) to make knowledge-source data accessible through high-performance [BioThings APIs](https://doi.org/10.1093/bioinformatics/btac017). All knowledge-source data is "open-source", but please look at the licensing information for each individual knowledge-source for full details. 

Each knowledge-source's data is:
* cleaned up and processed. The data is often organized by unique entity (ex: by individual gene) or by unique association (ex: unique combo of subject-predicate-object)
* put into individual APIs and hosted at https://biothings.transltr.io/

# Access / Interfaces

**These BioThings APIs do not comply to the [TRAPI standard](https://github.com/NCATSTranslator/ReasonerAPI)**. More information on how to query each API directly is provided in [their SmartAPI registrations](https://smart-api.info/registry?tags=biothings). Their individual pages in https://biothings.transltr.io/ also have examples of how to query each API directly. 

However, in collaboration with the Exploring Agent team, these BioThings APIs are accessible as TRAPI KP services through:
- the `/team/` and `/smartapi/` endpoints of [BioThings Explorer](https://github.com/NCATSTranslator/Translator-All/wiki/BioThings-Explorer-(BTE)) (see [SmartAPI registration](https://smart-api.info/ui/dc91716f44207d2e1287c727f281d339) for details)
- the [Service-Provider TRAPI registration](https://smart-api.info/ui/36f82f05705c317bac17ddae3a0ea2f0)

In these situations, BioThings Explorer acts as a "TRAPI wrapper/transformer" that queries the BioThings APIs and processes their responses into knowledge-graphs that follow TRAPI and [biolink-model](https://github.com/biolink/biolink-model/) standards (for node categories, edge predicates, etc). 

# Knowledge Sources

This list includes the server url for each BioThings API, the SmartAPI registration, and the Translator wiki page for the knowledge source. 


| API Name | Link to API | SmartAPI Registration | Knowledge Source |
| ------------- | ------------- | ------------- | ------------- |
| BioThings AGR | https://biothings.transltr.io/agr | [Link](https://smart-api.info/ui/68f12100e74342ae0dd5013d5f453194) | [AGR](https://github.com/NCATSTranslator/Translator-All/wiki/Alliance-of-Genome-Resources) |
| BioThings BindingDB | https://biothings.transltr.io/bindingdb | [Link](https://smart-api.info/ui/38e9e5169a72aee3659c9ddba956790d) | [BindingDB](https://github.com/NCATSTranslator/Translator-All/wiki/BindingDB) |
| BioThings BioPlanet Pathway-Disease | https://biothings.transltr.io/bioplanet_pathway_disease | [Link](https://smart-api.info/ui/55a223c6c6e0291dbd05f2faf27d16f4) | [BioPlanet](https://github.com/NCATSTranslator/Translator-All/wiki/BioPlanet) |
| BioThings BioPlanet Pathway-Gene | https://biothings.transltr.io/bioplanet_pathway_gene | [Link](https://smart-api.info/ui/b99c6dd64abcefe87dcd0a51c249ee6d)  | [BioPlanet](https://github.com/NCATSTranslator/Translator-All/wiki/BioPlanet) |
| BioThings DDInter | https://biothings.transltr.io/ddinter | [Link](https://smart-api.info/ui/00fb85fc776279163199e6c50f6ddfc6) | [DDInter](https://github.com/NCATSTranslator/Translator-All/wiki/DDInter) |
| BioThings DGIdb | https://biothings.transltr.io/dgidb | [Link](https://smart-api.info/ui/e3edd325c76f2992a111b43a907a4870) | [DGIdb](https://github.com/NCATSTranslator/Translator-All/wiki/DGIdb) |
| BioThings DISEASES | https://biothings.ncats.io/DISEASES | [Link](https://smart-api.info/ui/a7f784626a426d054885a5f33f17d3f8) | [DISEASES](https://github.com/NCATSTranslator/Translator-All/wiki/Diseases) |
| BioThings EBIgene2phenotype | https://biothings.transltr.io/ebigene2phenotype | [Link](https://smart-api.info/ui/1f47552dabd67351d4c625adb0a10d00) | [EBIgene2phenotype](https://github.com/NCATSTranslator/Translator-All/wiki/EBI-Gene2Phenotype) |
| BioThings Gene Ontology Biological Process | https://biothings.transltr.io/go_bp | [Link](https://smart-api.info/ui/cc857d5b7c8b7609b5bbb38ff990bfff) | [GO](https://github.com/NCATSTranslator/Translator-All/wiki/GO) |
| BioThings Gene Ontology Cellular Component | https://biothings.transltr.io/go_cc | [Link](https://smart-api.info/ui/f339b28426e7bf72028f60feefcd7465) | [GO](https://github.com/NCATSTranslator/Translator-All/wiki/GO) |
| BioThings Gene Ontology Molecular Activity | https://biothings.transltr.io/go_mf | [Link](https://smart-api.info/ui/34bad236d77bea0a0ee6c6cba5be54a6) | [GO](https://github.com/NCATSTranslator/Translator-All/wiki/GO) |
| BioThings GTRx | https://biothings.transltr.io/gtrx | [Link](https://smart-api.info/ui/316eab811fd9ef1097df98bcaa9f7361) | [GTRx](https://github.com/NCATSTranslator/Translator-All/wiki/GTRx) |
| BioThings Human Phenotype Ontology | https://biothings.transltr.io/hpo | [Link](https://smart-api.info/ui/a5b0ec6bfde5008984d4b6cde402d61f) | [HPO](https://github.com/NCATSTranslator/Translator-All/wiki/HPO) |
| BioThings iDISK | https://biothings.transltr.io/idisk | [Link](https://smart-api.info/ui/32f36164fabed5d3abe6c2fd899c9418) | [iDISK](https://github.com/NCATSTranslator/Translator-All/wiki/iDISK) |
| BioThings InnateDB | https://biothings.transltr.io/innatedb | [Link](https://smart-api.info/ui/e9eb40ff7ad712e4e6f4f04b964b5966) | [InnateDB](https://github.com/NCATSTranslator/Translator-All/wiki/InnateDB) |
| BioThings MGIgene2phenotype | https://biothings.transltr.io/mgigene2phenotype | [Link](https://smart-api.info/ui/77ed27f111262d0289ed4f4071faa619) | [MGI](https://github.com/NCATSTranslator/Translator-All/wiki/MGI) |
| BioThings PFOCR | https://biothings.transltr.io/pfocr | [Link](https://smart-api.info/ui/edeb26858bd27d0322af93e7a9e08761) | [PFOCR](https://github.com/NCATSTranslator/Translator-All/wiki/PFOCR) |
| BioThings RARe-SOURCE | https://biothings.transltr.io/rare_source | [Link](https://smart-api.info/ui/b772ebfbfa536bba37764d7fddb11d6f) | [RARe-SOURCE](https://github.com/NCATSTranslator/Translator-All/wiki/RARe-SOURCE) |
| BioThings Rhea | https://biothings.transltr.io/rhea | [Link](https://smart-api.info/ui/03283cc2b21c077be6794e1704b1d230) | [Rhea](https://github.com/NCATSTranslator/Translator-All/wiki/Rhea) |
| BioThings SEMMEDDB | https://biothings.transltr.io/semmeddb | [Link](https://smart-api.info/ui/1d288b3a3caf75d541ffaae3aab386c8) | [SemMedDB](https://github.com/NCATSTranslator/Translator-All/wiki/SemMedDB) |
| BioThings SuppKG | https://biothings.transltr.io/suppkg | [Link](https://smart-api.info/ui/b48c34df08d16311e3bca06b135b828d) | [SuppKG](https://github.com/NCATSTranslator/Translator-All/wiki/SuppKG) |
| BioThings Therapeutic Target Database (TTD) | https://biothings.transltr.io/ttd | [Link](https://smart-api.info/ui/e481efd21f8e8c1deac05662439c2294) | [TTD](https://github.com/NCATSTranslator/Translator-All/wiki/TTD) |
| BioThings UBERON Ontology | https://biothings.transltr.io/uberon | [Link](https://smart-api.info/ui/ec6d76016ef40f284359d17fbf78df20) | [UBERON](https://github.com/NCATSTranslator/Translator-All/wiki/Uberon) |

# Source Code / Repo for issues

* For these BioThings APIs: https://github.com/biothings/pending.api
* For BioThings Explorer: https://github.com/biothings/biothings_explorer

# External Documentation

* paper on BioThings toolkit (SDK) used to create these APIs: https://doi.org/10.1093/bioinformatics/btac017
* BioThings Explorer paper: https://doi.org/10.1093/bioinformatics/btad570