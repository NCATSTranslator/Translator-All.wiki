[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description

Multiomics Provider extracts knowledge graphs from the public datasets, ISB-internal datasets from multiple omics and clinical info from cancer, wellness end EHR datasets. We mainly focused on the gene interactions in different tissues or diseases, and extend gene-gene interaction to gene-drug association as well as gene-disease associations. 

* Big GIM (Gene Interaction Miner), function interaction data for all pairs of genes.  Functional interaction data are available from four different sources:  1) tissue-specific gene expression correlations from healthy tissue  samples (GTEx), 2) tissue-specific gene expression correlations from  cancer samples (TCGA), 3) tissue-specific probabilities of function  interaction (GIANT), and 4) direct interactions (BioGRID).

* Big CLAM (Cell Line Association Miner), integrates large-scale high-quality data of various cell line  resources to uncover associations between genomic and molecular features of cell lines, drug response measurements and gene knockdown viability  scores. The cell line data comes from five different sources: 1) CCLE -  Cancer Cell Line Encyclopedia, 2) GDSC - Genomics of Drug Sensitivity in Cancer, 3) CTRP - Cancer Therapeutics Response Portal, 4) CMap -  Connectivity Map, and 5) CDM - Cancer Dependency Map.

* DOCKET: A collection of tools for extracting knowledge from multiomics data.

* Wellness KP: It presents significant statistical correlations between blood analytes as measured in a cohort of largely healthy individuals.

* Drug Response KP, presents the associations between the mutated genes and drug sensitivity (IC50) in different tumor types using the GDSC dataset (Francesco Iorio et al., Cell, 2016). It features with nodes as Gene.mut and Drug, and edges as associated with sensitivity of or associated with resistance of. 

* Tumor gene mutation KP, presents the highly frequent mutated genes in different tumor types using the TCGA datasets in ISB-CGC. It reflects the gene - disease by analyzing the mutation frequency of each association. 

## Team Contact:
Gustavo Glusman (Gustavo@isbscience.org)

# Interfaces

## Big GIM II
* http://biggim.ncats.io/api (Big GIM I, old version )
* https://biothings.ncats.io/biggim (Big GIM I KP)
* https://biothings.ncats.io/drug_response_kp (Drug Response KP)
* https://biothings.ncats.io/tcga_mut_freq_kp (Tumor gene mutation KP)

## Multiomics Wellness KP
* https://biothings.ncats.io/multiomics_wellness_kp

## Clinical Risk KP
* https://biothings.ncats.io/clinical_risk_kp
* COVID KP

# Knowledge Sources

See description above.

# Source Code

[![DOCKET multiomics provider](https://img.shields.io/github/stars/PriceLab/DOCKET?label=DOCKET&style=social)](https://github.com/PriceLab/DOCKET) 

## Deployment

[Running instructions](https://drive.google.com/drive/u/0/folders/19CT2bu1kzVnXgORhgIQijJd7x8O8Ez6D)

# External Documentation

It should be all here! If something is missing, please contact us.


