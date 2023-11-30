**Original Source:** Big Cell Line Association Miner (BigCLAM)

**Description:** Big GIM stands for Gene Interaction Miner. Big GIM is a set of Google BigQuery tables that contain interaction data for pairs of genes in 4 areas:

1. tissue-specific gene expression correlations from healthy tissue (GTEx)
1. tissue-specific gene expression correlations from cancer samples (TCGA)
1. tissue-specific probabilities of function interaction (GIANT)
1. direct gene interactions (BioGRID)

1 and 2 were computed using Spearman rank correlation using MATLAB for all pairs of genes in the data where the coefficient of variation of the expression of both genes was at least 0.05, the number of samples with gene expression values greater than 0 is at least 5, there are at least 25 samples with expression values for both genes.

BigGIM_70 = R value of .7 to be kept BigGIM_80 = R value of .8 to be kept BigGIM_90 = R value of .9 to be kept

**Example edge:**

**URL:** [github.com/PriceLab/translator-bigquery-api](https://github.com/PriceLab/translator-bigquery-api)