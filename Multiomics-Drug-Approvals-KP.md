**Description**: The Multiomics Drug Approvals KP, created and maintained by the [Multiomics Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Provider), provides assertions about regulatory approvals of drug interventions for treating diseases, and observations of off-label use of drug interventions. These assertions and observations are derived through integration of content from [DailyMed](https://dailymed.nlm.nih.gov/dailymed/) and the FDA's [adverse-event reporting system](https://www.fda.gov/drugs/surveillance/questions-and-answers-fdas-adverse-event-reporting-system-faers) (FAERS).

**Example**: The Multiomics Drug Approvals KP shows that [leuprolide](https://gsrs.ncats.nih.gov/ginas/app/beta/substances/37JNS02E7V) treats [prostate cancer](https://monarchinitiative.org/MONDO:0008315). This assertion is supported by 11 approved New Drug Applications, including [NDA019732](https://fda.report/NDC/0074-3642), and 7 product labels, including [LEUPROLIDE ACETATE DEPOT- leuprolide acetate kit](https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=1563a30b-66e0-445d-ba3e-1ccd5218133f).  
The Multiomics Drug Approvals KP also shows that [risperidone](https://gsrs.ncats.nih.gov/ginas/app/beta/substances/95270949-f3d1-440d-8635-faa62495c858) is applied to treat [ADHD](https://monarchinitiative.org/MONDO:0007743), off-label. This observation is supported by tens of thousands of case reports in FAERS.

**Key methodologic metrics provided on edges**: TBD.

The graph currently uses biolink:treats and biolink:applied_to_treat as predicates. Node categories include biolink:SmallMolecule, biolink:ChemicalEntity, and biolink:MolecularMixture for the interventions, and biolink:Disease and biolink:PhenotypicFeature for the conditions. 

**Modes of access**: This BioThings API does not comply to the [TRAPI standard](https://github.com/NCATSTranslator/ReasonerAPI). However, in collaboration with the [Exploring Agent team](https://github.com/NCATSTranslator/Translator-All/wiki/Exploring-Agent), this BioThings API is accessible as a TRAPI KP service through:
- BioThings Explorer: https://biothings.ncats.io/multiomics_drug_approvals_kp (not up yet)
- SmartAPI: https://smart-api.info/ui/... TBD

In these situations, BioThings Explorer acts as a "TRAPI wrapper/transformer" that queries the BioThings APIs and processes their responses into knowledge-graphs that follow TRAPI and [biolink-model](https://github.com/biolink/biolink-model/) standards (for node categories, edge predicates, etc). 

**Data Sources Used** - 
* FDA DailyMed
* FDA FAERS
