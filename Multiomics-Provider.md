[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

The Multiomics Provider Team provides multiple KPs. We extract knowledge graphs from public datasets, multiomics datasets from the Institute for Systems Biology (ISB), and clinical information from cancer, wellness and EHR datasets. We focus on gene interactions in different tissues or diseases, extend gene-gene interaction to gene-drug association as well as gene-disease associations, and derive correlations and disease risk associations from wellness data and electronic health records.

# Knowledge Providers, exposed through Service Provider, Plover, or Plater

* [Clinical EHR Risk KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-EHR-Risk-KP): Provides knowledge derived from machine-learning risk models, which were developed on real-world-evidence from 20,000,000 electronic health records (EHRs) across five states. Node types include diseases, drugs and labs. Edges include predicates for risk and association.

* [EHR MLA May Treat KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-EHRMLA-May-Treat-KP): Provides knowledge derived from machine-learning risk models, which were developed on real-world-evidence from 20,000,000 electronic health records (EHRs) across five states. Node types include diseases and drugs. Edges include predicates for association.

* [EHR MLA Clinical Connections KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-EHRMLA-Clinical-Connections-KP): Provides knowledge derived from machine-learning risk models, which were developed on real-world-evidence from 20,000,000 electronic health records (EHRs) across five states. Node types include diseases, drugs, and labs. Edges include predicates for association.

* [BigGIM Drug Response KP](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Drug-Response-KP): Presents associations between mutated genes and drug sensitivity (IC50) in different tumor types using the GDSC dataset (Francesco Iorio et al., Cell, 2016). It features with nodes as Gene.mut and Drug, and edges as associated with sensitivity of or associated with resistance of.

* [Wellness KP](https://github.com/NCATSTranslator/Translator-All/wiki/Wellness-KP): Presents significant statistical correlations between blood analytes as measured in a cohort of largely healthy individuals.

* [Clinical Trials KP](https://github.com/NCATSTranslator/Translator-All/wiki/Clinical-Trials-KP): ClinicalTrials.gov: Presents conditions/diseases and interventions (including drugs) that were tested as part of a clinical trial registered in ClinicalTrials.gov.

* [Drug Approvals KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Drug-Approvals-KP): Presents assertions about regulatory approvals of drug interventions for treating diseases, and observations of off-label use of drug interventions.

* [Microbiome KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Microbiome-KP): Presents relationships bridging various microbiome taxa and microbial pathways with host health.

## Team Contacts:
Overall: Gwênlyn Glusman (gglusman@isbscience.org)  
EHR Risk KP and EHR MLA KPs: Jennifer Hadlock (jhadlock@isbscience.org)  
BigGIM-DrugResponse KP: Guangrong Qin (gqin@isbscience.org)

# Interfaces

## Clinical EHR Risk Data
* [Clinical EHR Risk KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-EHR-Risk-KP)
  * Smart API: https://biothings.ncats.io/multiomics_ehr_risk_kp
  * TRAPI: https://api.bte.ncats.io/v1/smartapi/d86a24f6027ffe778f84ba10a7a1861a/query

## EHR MLA May Treat Data
* [EHR MLA May Treat KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-EHRMLA-May-Treat-KP)
  * Smart API: http://smart-api.info/registry?q=eb4e66886fe5c178ae41977cea2c6307
  * TRAPI: https://trapi-openapi.apps.renci.org/trapi/infores%3Aautomat-ehr-may-treat-kp/1.5.0

## EHR MLA Clinical Connections Data
* [EHR MLA Clinical Connections KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-EHRMLA-Clinical-Connections-KP)
  * Smart API: XXX
  * TRAPI: XXX

## Big GIM (Gene Interaction Miner)
All "Big GIM I", "Big GIM II: Drug Response KP"  and "Big GIM II: Tumor gene mutation KP" will be combined to a single endpoint, same as the Big GIM II: Drug Response KP. </br>
* [Big GIM I](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-I)
  * Smart API: https://biothings.ncats.io/biggim
  * TRAPI: https://api.bte.ncats.io/v1/smartapi/520851943d84a639c23b0a2116e6e83c/query
* [Big GIM II: Drug Response KP](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Drug-Response-KP)
  * Smart API: https://biothings.ncats.io/drug_response_kp
  * TRAPI: https://api.bte.ncats.io/v1/smartapi/adf20dd6ff23dfe18e8e012bde686e31/query
* [Big GIM II: Tumor gene mutation KP](https://github.com/NCATSTranslator/Translator-All/wiki/Big-GIM-II:-Tumor-gene-mutation-KP)
  * Smart API: https://biothings.ncats.io/tcga_mut_freq_kp
  * TRAPI: https://api.bte.ncats.io/v1/smartapi/5219cefb9d2b8d5df08c3a956fdd20f3/query

## Wellness
* [Wellness KP](https://github.com/NCATSTranslator/Translator-All/wiki/Wellness-KP)
  * Smart API: https://biothings.ncats.io/multiomics_wellness_kp
  * TRAPI: https://api.bte.ncats.io/v1/smartapi/02af7d098ab304e80d6f4806c3527027/query

## Clinical Trials
* [Clinical Trials KP](https://github.com/NCATSTranslator/Translator-All/wiki/Clinical-Trials-KP)
  * Smart API: https://smart-api.info/registry?q=e51073371d7049b9643e1edbdd61bcbd
  * TRAPI: https://multiomics.rtx.ai:9990/ctkp

## Drug Approvals
* [Drug Approvals KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Drug-Approvals-KP)
  * Smart API: https://smart-api.info/ui/edc04feaf16c12424737988ce2e90d60
  * TRAPI: https://multiomics.rtx.ai:9990/dakp

## Microbiome
* [Microbiome KP](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Microbiome-KP)
  * Smart API: https://smart-api.info/ui/a8be4ea3fe8fa80a952ead0b3c5e4bc1
  * TRAPI: https://multiomics.ci.transltr.io/mbkp

## Legacy APIs - not for use with TRAPI, but available for other KP teams
* Big GIM I function interaction data for all pairs of genes.  Data from four different sources: 1) tissue-specific gene expression correlations from healthy tissue samples (GTEx), 2) tissue-specific gene expression correlations from cancer samples (TCGA), 3) tissue-specific probabilities of function interaction (GIANT), and 4) direct interactions (BioGRID).

* Big CLAM (Cell Line Association Miner), integrates large-scale high-quality data from various cell line resources to uncover associations between genomic and molecular features of cell lines, drug response measurements and gene knockdown viability scores. Data comes from five different sources: 1) CCLE - Cancer Cell Line Encyclopedia, 2) GDSC - Genomics of Drug Sensitivity in Cancer, 3) CTRP - Cancer Therapeutics Response Portal, 4) CMap -  Connectivity Map, and 5) CDM - Cancer Dependency Map.

* Big GIM I, old version
  * Smart API: http://biggim.ncats.io/api

# Try it out! TRAPI Query examples
  https://docs.google.com/document/d/1ti6yOzokQ6lt4GD-fc0yGyFfRXSDQ-UG0mkn26P0ynU/edit

# Source Code

[![DOCKET multiomics provider](https://img.shields.io/github/stars/PriceLab/DOCKET?label=DOCKET&style=social)](https://github.com/PriceLab/DOCKET) 

## Deployment

[Running instructions](https://drive.google.com/drive/u/0/folders/19CT2bu1kzVnXgORhgIQijJd7x8O8Ez6D)

# External Documentation

It should be all here! If something is missing, please contact us.
