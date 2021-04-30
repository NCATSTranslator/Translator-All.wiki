# EHR Clinical Risk KP
[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)


The EHR Clinical Risk KP is created and maintained by the [Multiomics Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Provider) team from the Institute for Systems Biology in Seattle, WA. Through a partnership with Providence/Swedish Health Services and Institute for Systems Biology, we are able to work with over 20 million EHRs from patients spanning 51 hospitals and 1085 clinics, across five states in the Western US, including Alaska, California, Montana, Oregon, Washington. We use these records to train a large collection of interpretable machine learning models which are integrated into a single large Knowledge Graph, with directed edges pointing from risk factors to a specific outcomes (diseases, phenotype or medication exposure).

## Building The KP

### The Models

As explained above, we use machine learning on EHRs to create interconnected models of disease outcomes, medication usage and laboratory results. We binarize all variables, where 1 indicates the presence of a disease or medication and 0 indicates no such disease or medication. For continuous laboratory results, we use the EHR-reported status to determine whether a particular result is high, low or neither. As such, we split each lab into two features: lab_high and lab_low where the specification of (1,0) or (0,1) indicates the lab result was high or low respectively, while "normal" (as defined by the reference ranges) and lack of lab result are mapped to (0,0).

We are currently using Logistic Regression models which fits a probability distribution over the binary outcomes as a sigmoid function:

<img src="https://github.com/NCATSTranslator/Translator-All/files/6379667/P.y.1._bm_theta_.pdf" width=230>

where the coefficients  <img src="https://github.com/NCATSTranslator/Translator-All/files/6379809/bm_theta.pdf" width=10> are found by minimizing the cross entropy or maximizing the log-likelihood of the data. These coefficients offer a nice interpretation as the rate at which the sigmoid jumps from 0 to 1 along each feature's direction i.e. the "steepness" of the S of the sigmoid, while <img src="https://github.com/NCATSTranslator/Translator-All/files/6379840/bm_theta.-1.pdf" width=30> gives a characteristic scale over which the sigmoid function will change from 0 to 1, i.e. the "width" of the S of the sigmoid. Our EHR Clinical Risk KG uses these coefficients as edge weights with edge predicate "associated_with_risk_for". The sign of the coefficient determines if the risk is increasing or decreasing, based on whether the sigmoid is increasing or decreasing along that particular feature direction. Namely, positive coefficients are associated with increased risk (due to the minus sign in the exponential in the denominator of the sigmoid), while negative is associated with decreased risk for. 

However, these nice interpretations must be used with caution within our EHR Clinical Risk KP. The center of the sigmoid along any feature direction depends on the values (and signs) of all the other coefficients, as well as the subset of features that a particular patient has. So a large coefficient, despite having a very rapid change from 0 to 1, might not increase the risk of a particular patient if the center of the sigmoid in that direction is at a large, positive value.

### The Graph

We currently have two versions of our KP integrated into Translator. 

#### EHR Clinical Risk KG Model A Predicates: associated_with_increased_for and associated_with_decreased_for

These predicates includes diseases and medications, indicated by a binary 1, 0 for whether they are present in a person's medical history or not. To include temporal information about our risk model, we split each patient's medical history into two separate data sets based on the date at which a given outcome was observed. For example, if patient X was diagnosed with disease D on January 1st 2021, then we would collect their medical history prior to that date. This allows some semblance of temporal information to be present, even if the model is not directly causal.

For each disease and medication, we first filter the features by using a chi-squared feature selector to obtain the most pertinent features, then we use those that subset to train the model. Finally, we pick the 100 largest coefficients (by magnitude) to include in the KG.

#### EHR Clinical Risk KG Model B Predicates: associated_with_risk_for, parent(related to)

The newest version of our KG is constructed in a simpler way than v1.0. We chose not to filter either by a chi-squared selector or the post-training feature selection and instead chose to focus on scaling our KP to include many more diseases and medications as well as labs. We scale the number of nodes up to [INSERT #] diseases, [INSERT #] of medications and [INSERT #] of labs.  As explained above, the lab results are split into lab_high and lab_low to indicate where in relation to common references ranges these results fall. Additionally, we have not added temporal information as we did in Model A. See Github #335. Therefore, the edges in Model B should be considered as associational edges rather than pseudo-predictive edges as before. We will integrate similar temporal information with an eye towards causality as we further develop our KP.

**Graph Properties**
* Disease nodes use Monarch Disease Ontology (MONDO) or Human Phenotype Ontology (HPO) identifiers, depending on the nature of the disease.
* Medication nodes use CHEMBL or CHEBI identifiers, depending on the nature of the medication.
* Laboratory results uses the [LOINC2HPO](https://hpo.jax.org/app/tools/loinc2hpo) tool to map LOINC codes to HPO identifiers.
* Edge weights are given by <img src="https://github.com/NCATSTranslator/Translator-All/files/6379809/bm_theta.pdf" width=10> as explained above.
* Edge predicates for v1.0 are "associated_with_increased_risk_for" if the coefficient is positive and "associated_with_decreased_risk_for" if the coefficient is negative.
* Edge predicates for v2.0 are "associated_with_risk_for" and "biolink:related_to"


## Resources

### Modes of Access 
  * Smart API: https://biothings.ncats.io/clinical_risk_kp
  * TRAPI: https://api.bte.ncats.io/v1/smartapi/1bef5ecbb0b9aee90023ce9faa2c8974/query
  * Ranking Agent: [ARAGORN](https://github.com/NCATSTranslator/Translator-All/wiki/Ranking-Agent)
  * Exploring Agent: [BioThings Explorer](https://github.com/NCATSTranslator/Translator-All/wiki/Exploring-Agent)
  * Expander Agent: [ARAX](https://github.com/NCATSTranslator/Translator-All/wiki/Expander-Agent)

### Knowledge Sources Accessed 
* Providence Health Service EHRs

### Source Code 
* Ryan?? Can we include or no?



