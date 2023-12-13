# Translator O&O Score Definitions - External

## Ordering Score 

**Synonyms:** Sugeno, Sugeno Integral, f-score

**Definition:** The **Ordering Score** is calculated as the Sugeno Integral, which is based on the concepts of "fuzzy measures" and "fuzzy integral", as described in Fuzzy Set Theory. The Ordering Score is based on three scoring factors: **Confidence Score**; **Clinical Evidence Score**; and **Novelty Score**. The fuzzy integral is used to aggregate those factors. The Ordering Score or Sugeno considers the aggregated importance of combinations of the scoring factors, where higher values are treated with greater importance than lower values, and it intuits that factors with low scores are not as relevant or important to the aggregation than factors with high scores.

## Confidence Score

**Synonyms:** g-score	

**Definition:** The **Confidence Score** combines the scores assigned to a given result by multiple reasoning agents, with an expected range of [0,1] for each score. The Confidence Score invokes an algorithm that implements the following logic: if a given result is scored as non-zero by only one reasoning agent, then that score is thresholded as [0,1-epsilon], with epsilon = 0.001, and considered the Confidence Score; if a given result is scored as non-zero by multiple reasoning agents, then the scores are added together and thresholded as [0,1].

## Clinical Evidence Score

**Synonyms:** Evidence	

**Definition:** The **Clinical Evidence Score** is calculated as a weighted average of the natural logarithm of the odds ratio for an observed real-world association between a drug exposure and a disease diagnosis, as asserted by Translator's clinical knowledge sources. The Clinical Evidence Score is thresholded as [0,1).

## Novelty Score

**Synonyms:** Novelty	

**Definition:** The **Novelty Score** is calculated using three factors: **Recency Factor**; **Molecular Similarity Factor**; and **FDA Approval Status**. The computation is performed for results that have been "inferred" by one or more reasoning agents; the computation is not performed for results that have been derived from curated knowledge sources and thus considered "fact". The Recency Factor refers to how current the publication support is for a given result; the Molecular Similarity Factor is based on chemical structure similarity between a predicted drug treatment and established drug treatments; and FDA Approval Status refers to the phase (Phase I, II, III, or IV) of US FDA approval for a predicted drug treatment. Note that the Novelty Score reflects the Translator System's assessment of the "novelty" of a given result, which may or may not align with a user's assessment of "novelty".

### Recency Factor

**Synonyms:** Recency	

**Definition:** The **Recency Factor** considers the number of supporting publications for a given result and the year of publication for the oldest supporting publication: these two values are combined into a sigmoid function to produce a value for recency of a given result. The Recency Factor is represented as a floating number between 0 and 1, where a recency factor near 1 indicates that a drug has very recent publication support.

### Molecular Similarity Factor	

**Synonyms:** Molecular Similarity	

**Definition:** The **Molecular Similarity Factor** compares the chemical structure of a predicted drug treatment with that of established treatments, as asserted by curated knowledge sources. The Molecular Similarity Factor is calculated using a cheminformatics algorithm that applies a Jaccard coefficient to assess the pairwise similarity between two molecules. The factor is represented as a floating number between 0 and 1, where a molecular similarity factor of 1 indicates that two molecules are structurally identical.

### FDA Approval Status		

**Synonyms:** Approval Status

**Defintion:** **FDA Approval Status** is provided for predicted drug treatments and refers to the clinical research phases required for US FDA approval of a new pharmaceutical or a new indication for an existing pharmaceutical. For the Novelty Score, FDA approval Status is treated as a binary value of 0 (FDA Approval for Marketing / FDA Clinical Research Phase 4) or 1 (FDA Clinical Research Phase 1, 2, or 3). Note that the source from which the FDA Approval Status is derived is ChEMBL (https://www.ebi.ac.uk/chembl/), which does not distinguish between FDA Approval for Marketing and FDA Clinical Research Phase 4. If a predicted drug treatment is a chemical entity that is not in clinical trials, then FDA approval status is treated as null and does not factor into the Novelty Score.

# Translator O&O Score Definitions - Internal

# Ordering Score

The Translator Ordering Score is computed for all Translator results (both "inferred" and asserted by curated knowledge sources) using the concepts of fuzzy measures and the fuzzy integral namely, the [Sugeno Integral](https://en.wikipedia.org/wiki/Sugeno_integral). The fuzzy integral is a method from [Fuzzy Set Theory](https://www.researchgate.net/profile/Hans-Juergen-Zimmermann/publication/226636095_Fuzzy_set_theory/links/5767e44508ae421c448dc8bc/Fuzzy-set-theory.pdf). To create the ordering score, the fuzzy integral is used to aggregate the factors used for computing the score. The factors are the Confidence Score, the Clinical Evidence Score, and the Novelty Score. These scores are created as described elsewhere. When computing the ordering score for results from curated sources, the novelty score is not used.

The main steps summarizing the computation are listed below:
The Sugeno Integral uses as input the values obtained for each of the factors and an importance weight for each. The first consideration is to order the factors based on their scores. Based on their order, the approach creates subsets combining the factors differently depending on the values attributed to each factor. These combination subsets (such as confidence and novelty) also have to receive importance weights. The technique we use to compute the importance weights of different subsets is based on the [fuzzy measure](https://en.wikipedia.org/wiki/Fuzzy_measure_theory).

1. Defining the fuzzy measure: The fuzzy measure (also called lambda measure) is used to assign importance weights to different subsets of the input space. It is represented by a function that takes subsets of the input space as inputs and produces their corresponding fuzzy values. Now that we have the importance weights for the combination subsets, we create fuzzy sets to represent them.

2. Evaluating Fuzzy Sets: Fuzzy sets capture the uncertainty and vagueness associated with the subsets created above. The elements in fuzzy sets are linked to each fuzzy set through membership functions that describe the degree of membership of each element to the fuzzy set.

3. Combining Fuzzy Sets: This combination process incorporates the importance weights assigned by the fuzzy measure to each fuzzy set.

4. Calculation of Aggregated Result: The Sugeno score is calculated by combining individual fuzzy sets by computing the maximum of minimums between the ordered set of a fuzzy set's membership value and the score of the contributing factor in the input.

For further details and reading please refer to the following sources below:
1. [Video Tutorial](https://www.youtube.com/watch?v=467iAANUTvw) 
2. [Ayub, Muhammed (2009) - Choquet and Sugeno Integral](https://www.diva-portal.org/smash/get/diva2:833444/FULLTEXT01.pdf) 

# Confidence Score

The SRI Confidence Score is generated by the [SRI Answer Appraiser](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Answer-Appraiser) and contributes to the [Translator f()-score](https://github.com/NCATSTranslator/Translator-All/wiki/Translator-f()%E2%80%90score).

The SRI Confidence Score iterates through the results from multiple ARAs,
    If only a single score is non-zero the result is thresholded to be in [0,1-epsilon] 
    If a result has non-zero scores from multiple ARAs,
    then all the scores are added together and thresholded to be in [0,1]
    
   The epsilon value is set to 0.001
   The reasoning behind this scoring method is that not many ARAs agree on returning a non zero score for a drug.
   There is a also a small negative correlation between scores of different ARAs. For these reasons, it was concluded that if multiple ARAs 
   return a non-zero score for a drug after the [Drug Conflation](https://github.com/RTXteam/DrugConflator) process has taken it should be scored higher than if just a single ARA returns 
    a drug

# Clinical Evidence Score

The Clinical Evidence Score is generated by the [SRI Answer Appraiser](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Answer-Appraiser) and contributes to the [Translator f()-score](https://github.com/NCATSTranslator/Translator-All/wiki/Translator-f()%E2%80%90score). It provides an indication of the degree to which observational clinical evidence (electronic health record data, clinical research study data) supports a given Translator result in response to the question: what drugs may treat disease X? The clinical evidence is derived from three Translator Clinical Knowledge Providers: [Columbia Open Health Data](https://github.com/NCATSTranslator/Translator-All/wiki/COHD-KP), the [Integrated Clinical and Environmental Exposures Service](https://github.com/NCATSTranslator/Translator-All/wiki/Exposures-Provider-ICEES), and [Multiomics EHR Risk Provider](https://github.com/NCATSTranslator/Translator-All/wiki/EHR-Risk-KP). Each of these knowledge providers exposes observed associations between drug prescriptions or administrations and disease diagnoses, although the precise meaning and derivational method of those associations varies by provider.

The SRI Clinical Evidence Score is calculated as a weighted average of the natural logarithm of the odds ratio for an observed association between a drug exposure and a disease outcome. The specific formula is:

    icees-kg: log_odds_ratio = OR1

    total_sample_size =  N1

    weight = W1 = N1/(N1 + N2 + N3)

    cohd: log_odds_ratio = OR2

    total_sample_size =  N2

    weight = W2 = N2/(N1 + N2 + N3)

    multiomics-ehr-risk-provider: log_odds_ratio = OR3

    total_sample_size =  N3

    weight = W3  = N3/(N1 + N2 + N3)

    clinical_evidence_score = (W1 * OR1 + W2 * OR2 + W3 * OR3) / (W1 + W2 + W3)


A cap of 10 is imposed on the |log_odds_ratio| for each clinical knowledge provider in order to avoid skewing the overall score due to extremely high log_odds_ratio values, which are uncommon and often reflect very large sample sizes. Finally, the overall score is normalized [0,1) using the `logistic normalization function` in Python. The key code block is:

`import numpy as np`

`def logistic_norm(x):`
    `return (1/(1+np.exp(-np.abs(x)))-0.5) * 2`

# Novelty Score 

This code computes the novelty score for the results obtained for a 1 hop response. This is computed inside the [SRI answer appraiser](https://github.com/NCATSTranslator/Translator-All/wiki/Standards-and-Reference-Implementation-(SRI)-Team).

The Novelty Score calculation would be skipped for a drug entity with available [Clinical Evidence](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Clinical-Evidence-Score).  

At the first step, the results are distinguished into so called ''known’’ whose resource_id is among inferring sources of 'infores:aragorn', 'infores:arax', 'infores:biothings-explorer', 'infores:improving-agent', 'infores:robokop' otherwise is called  ``unknown’’.  

The Novelty Score considers three factors, namely, **Recency**, **Molecular structure Similarity** and **FDA Approval Status**.

1. **Recency**:
  - The list PMID/PMC-ID of publications associated to each drug are collected from the EPC attributes where attribute_type_id is among 'biolink:publications' or 'biolink:Publication' or 'biolink:publication'.
  - The PMID/PMC-ID are sent to the API of [Text Mining Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Text-Mining-Provider) KP returning the publishing date for each publication    
  
The number of publications and age of oldest publication are combined into a Sigmoid function to produce a value for recency for the result. The recency is a floating number between 0 and 1; a very recent drug would have the recency of 1. The computed recency value is used as a base value to be modified by other factors to reach the final Novelty Score.	

2. **Molecular Structure Similarity**:

When the result is a drug, the molecular similarity is computed by comparing the drug in the result against all drugs indicated in lookup (known) results produced for the same query. a pervasive concept in chemistry, it is essential to many aspects of chemical reasoning and analysis. It computes a drug entity’s pairwise structure similarity to prior drug entities. This is computed as follows:
  - The drug entity’s ID is sent to the API of [Molecular Data Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Molecular-Data-Provider) KP to extract the Simplified Molecular-Input Line-Entry system (SMILE).
  - [Open-source Cheminformatics software (RDKit)](https://www.rdkit.org/) is used to calculate the pairwise similarity between two drug entities by calculating the Jaccard coefficient. Finally, the global similarity in our study would be the highest similarity score between the target drug entity against the other existing ``known’’ drugs. The similarity score is a floating number between 0 and 1 where 1 represents the score between two completely similar molecules. Indicate how it modified the base recency number.

3. **FDA Approval Status**:
  - When the result is a drug, we consider if it is either FDA approved or not (including different FDA drug stages) assigned to be 0 and 1, respectively. The novelty score of a drug entity with FDA approval, reduced by 0.85 coefficient.

The calculation of the Novelty Score for each drug entity begins with evaluating recency, which takes into account the number of associated publications and the age of the oldest publication. Subsequently, the impact of molecular similarity and FDA approval status is applied to modify the initial Novelty Score. Specifically, if the molecular similarity is below 0.5, indicating a relatively unique molecule, the Novelty Score receives a boost via a coefficient. However, if the drug entity possesses FDA approval, the Novelty Score is reduced by a coefficient of 0.85.
In cases where recency calculation is not feasible for a particular drug entity, the base of the Novelty Score is established using molecular similarity.

# Novelty Score (Code Annotation)

This code computes the novelty score for the results obtained for a 1 hop response. This is computed inside the [SRI answer appraiser](https://github.com/NCATSTranslator/Translator-All/wiki/Standards-and-Reference-Implementation-(SRI)-Team).

The Novelty Score calculation would be skipped for a drug entity with available [Clinical Evidence](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Clinical-Evidence-Score).  
At the first step, the results are distinguished into so called ''known’’ whose resource_id is among inferring sources of 'infores:aragorn', 'infores:arax', 'infores:biothings-explorer', 'infores:improving-agent', 'infores:robokop' otherwise is called  ``unknown’’.  

The Novelty Score considers three factors, namely, **Recency**, **Molecular structure Similarity** and **FDA Approval**.

## Recency
  - The list PMID/PMC-ID of publications associated to each drug are collected from the EPC attributes where attribute_type_id is among 'biolink:publications' or 'biolink:Publication' or 'biolink:publication'.
  - The PMID/PMC-ID are sent to the API of [Text Mining Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Text-Mining-Provider) KP returning the publishing date for each publication    
  
The number of publications and age of oldest publication are combined into a Sigmoid function to produce a value for recency for the result. The recency is a floating number between 0 and 1; a very recent drug would have the recency of 1. The computed recency value is used as a base value to be modified by other factors to reach the final Novelty Score.	

## Molecular Structure Similarity

When the result is a drug, the molecular similarity is computed by comparing the drug in the result against all drugs indicated in lookup (known) results produced for the same query. a pervasive concept in chemistry, it is essential to many aspects of chemical reasoning and analysis. It computes a drug entity’s pairwise structure similarity to prior drug entities. This is computed as follows:
  - The drug entity’s ID is sent to the API of [Molecular Data Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Molecular-Data-Provider) KP to extract the Simplified Molecular-Input Line-Entry system (SMILE).
  - [Open-source Cheminformatics software (RDKit)](https://www.rdkit.org/) is used to calculate the pairwise similarity between two drug entities by calculating the Jaccard coefficient. Finally, the global similarity in our study would be the highest similarity score between the target drug entity against the other existing ``known’’ drugs. The similarity score is a floating number between 0 and 1 where 1 represents the score between two completely similar molecules. Indicate how it modified the base recency number.

## FDA Approval Status
  - When the result is a drug, we consider if it is either FDA approved or not (including different FDA drug stages) assigned to be 0 and 1, respectively. The novelty score of a drug entity with FDA approval, reduced by 0.85 coefficient.

The calculation of the Novelty Score for each drug entity begins with evaluating recency, which takes into account the number of associated publications and the age of the oldest publication. Subsequently, the impact of molecular similarity and FDA approval status is applied to modify the initial Novelty Score. Specifically, if the molecular similarity is below 0.5, indicating a relatively unique molecule, the Novelty Score receives a boost via a coefficient. However, if the drug entity possesses FDA approval, the Novelty Score is reduced by a coefficient of 0.85.
In cases where recency calculation is not feasible for a particular drug entity, the base of the Novelty Score is established using molecular similarity.


![O O-graphic](https://github.com/NCATSTranslator/Ordering-Organizing/assets/26254388/34fd08ca-d9c9-45bf-8757-1045a3557555)