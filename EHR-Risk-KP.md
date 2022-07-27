# EHR Clinical Risk KP
[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)

The EHR Clinical Risk KP is created and maintained by the [Multiomics Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Provider) team from the Institute for Systems Biology in Seattle, WA. Through a partnership with Providence/Swedish Health Services and Institute for Systems Biology, we are able to work with over 26 million EHRs from patients spanning 52 hospitals and 1085 clinics across seven states in the US, including Alaska, California, Montana, Oregon, Washington, Texas, and New Mexico. We use these records to train a large collection of interpretable machine learning models which are integrated into a single large Knowledge Graph, with directed edges pointing from risk factors to specific outcomes (diseases, phenotype, or medication exposure).

## Using the KP
Our KP can be used in a variety of interesting ways, but we suggest the following uses with example queries:

* Hypothesis Generation for Drug Repurposing--The greatest strength of our KP is as a hypothesis generator, especially as a first step in moving from clinical to biological reasoning. While our KP does not directly have biological information, other KPs within Translator includes predicates that relate genes, proteins, and the like to certain drugs or diseases. Our clinical risk KP can be, for example, queried using a 1-hop query to identify which drugs or diseases may decrease the risk for another disease or queried using a multi-hop query to see if there are biological entities that are related to those drugs or diseases. 

* Interpretation of Lab Results--The inclusion of labs in model B allows the user to search for possible causes of bizarre lab results. If you get back a surprising lab result, one can construct a 1-hop query on our KP to see which diseases/medications have that particular lab result as a risk factor. If the patient is on a medication or has a disease returned by the query, it can offer a possible explanation for the result. If not, one can then use the query results to further investigate the cause of the result, either within the Translator or some other external source. **NOTE: We do not recommend using our KP directly for clinical diagnosis. Only as a resource into possible avenues through which a clinician can further investigate. For more info, see the "Building the KP section below.**

* Identification of Potential Unique Comorbidities-- The disease-to-disease predicates allow one to identify common and not-so-common comorbidities. However, this too must be interpreted with caution. One drawback to the Logistic Regression models (see below) is that it can lead to large weights for uncommon disease combinations. This is largely due to the scarcity of data points with unique comorbidity combinations. For instance, in an internal test performed by our group, we found that a disease affecting an organ present in males was returned as a high-risk factor for a disease affecting an organ present in females. This is clearly a very interesting combination of comorbidities since these organs are very rarely simultaneously present in a single individual. However, there have been a few documented cases of patients who exhibit both. The large weight given to the male-associated feature was due to a large imbalance between patients who exhibited both the feature and the female-associated outcome and those who only had the former. Identifying such unique or contradictory results can identify unique comorbidities that may have some very interesting underlying mechanisms worthy of further investigation. 

## Building The KP

### The Models

As explained above, we use machine learning on EHRs to create interconnected models of disease outcomes, medication usage, and laboratory results. We binarize all variables, where 1 indicates the presence of a disease or medication and 0 indicates no such disease or medication. We use the EHR-reported status for continuous laboratory results to determine whether a particular result is high, low, or neither. As such, we split each lab into two features: lab_high and lab_low, where the specification of (1,0) or (0,1) indicates the lab result was high or low, respectively, while "normal" (as defined by the reference ranges) and lack of lab result are mapped to (0,0).

We are currently using Logistic Regression models, which fits a probability distribution over the binary outcomes as a sigmoid function:

<img src="https://github.com/NCATSTranslator/Translator-All/files/6379667/P.y.1._bm_theta_.pdf" width=230>

where the coefficients  <img src="https://github.com/NCATSTranslator/Translator-All/files/6379809/bm_theta.pdf" width=10> are found by minimizing the cross entropy or maximizing the log-likelihood of the data, these coefficients offer a nice interpretation as the rate at which the sigmoid jumps from 0 to 1 along each feature's direction i.e. the "steepness" of the S of the sigmoid, while <img src="https://github.com/NCATSTranslator/Translator-All/files/6379840/bm_theta.-1.pdf" width=30> gives a characteristic scale over which the sigmoid function will change from 0 to 1, i.e. the "width" of the S of the sigmoid. Our EHR Clinical Risk KG uses these coefficients as edge weights with the edge predicate "associated_with_risk_for." The sign of the coefficient determines if the risk is increasing or decreasing, based on whether the sigmoid is increasing or decreasing along that particular feature direction. Namely, positive coefficients are associated with increased risk (due to the minus sign in the exponential in the denominator of the sigmoid), while negative is associated with decreased risk. 

However, these nice interpretations must be used with caution within our EHR Clinical Risk KP. The center of the sigmoid along any feature direction depends on the values (and signs) of all the other coefficients and the subset of features that a particular patient has. So a large coefficient, despite having a very rapid change from 0 to 1, might not increase the risk of a particular patient if the center of the sigmoid in that direction is at a large, positive value.

Even though the model coefficients are very important for how strong the associations between nodes are, we use the Area Under the Curve” (AUC) of “Receiver Characteristic Operator” (ROC) to measure the performance of our multivariable logistic regression. AUC-ROC is a performance measurement for a binary classification model, averaging the performance measures across different classification thresholds. It is the area under the curve where the True Positive Rate plot against the False Positive Rate ranges from 0 to 1. 

### The Graph

We currently have two versions of our KP integrated into Translator. 

#### EHR Clinical Risk KG Model A Predicates: associated_with_increased_likelihood_of and associated_with_decreased_likelihood_of

This model includes diseases and medications as nodes, indicated by a binary 1, 0 for whether they are present in a person's medical history or not. The predicates linking those nodes allow for some degree of temporal influence but are not explicitly a causal model. To include this temporal information, we split each patient's 5-year medical history into two separate data sets of three years and two years. We then selected the features we wished to train on from the 3-year period and selected the outcome we wished to predict from the 5-year period. This allowed us to predict whether or not having certain features in the past influenced having different features in the future, thus giving us a pseudo-predictive model. We caution the reader not to ascribe causal meaning to these relations but instead use them as the first step in possible causal analysis. 

For each disease and medication, we first filter the features by using a chi-squared feature selector to obtain the most pertinent features, then we use those that subset to train the model. Finally, we pick the 100 largest coefficients (by magnitude) to include in the KG.

#### EHR Clinical Risk KG Model B Predicates: associated_with_risk_for, parent(related to)

The newest version of our KG is constructed in a simpler way than v1.0. We chose not to filter either by a chi-squared selector or the post-training feature selection and instead chose to focus on scaling our KP to include many more diseases and medications as well as labs.  As explained above, the lab results are split into lab_high and lab_low to indicate where these results fall in relation to common references. Additionally, we have not added temporal information as we did in Model A. Therefore, the edges in Model B should be considered as associational edges rather than pseudo-predictive edges as before. See Github #335. We will integrate similar temporal information with an eye toward causality as we further develop our KP.

**Graph Properties**
* Disease nodes use Monarch Disease Ontology (MONDO) or Human Phenotype Ontology (HPO) identifiers, depending on the nature of the disease.
* Medication nodes use CHEMBL or CHEBI identifiers, depending on the nature of the medication.
* Laboratory results use the [LOINC2HPO](https://hpo.jax.org/app/tools/loinc2hpo) tool to map LOINC codes to HPO identifiers.
* Edge weights are given by <img src="https://github.com/NCATSTranslator/Translator-All/files/6379809/bm_theta.pdf" width=10> as explained above.
* Edge predicates for model A are "associated_with_increased_likelihood_of" if the coefficient is positive and "associated_with_decreased_likelihood_of" if the coefficient is negative.
* Edge predicates for model B are "associated_with_risk_for" and "biolink:related_to"

## [KP Associations and Evidence/Provenance Requirements](https://docs.google.com/spreadsheets/d/1WDkqNMhy7aer_3-JB4SCVhp1MZeFYZjCnYuRCnoZguo/edit#gid=1484827769)
[Clinical KP use cases](https://docs.google.com/document/d/1zJdVFrbM5sQnDrxcsAXmhVMcFDTmjznPQIy_sPRyN5E/edit)
   * Supporting_study_metadata: In the future, this will refer to a PubMed paper.
   * Supporting_study_method_type: multivariable logistic regression.
   * Supporting_study_performance metrics: AUROC
   * Supporting_study_size: different per entity: currently expressed as order_of_magnitude to avoid differential privacy attacks
   * Supporting_study_cohort_inclusion_exclusion_criteria: age < 18
   * Supporting_study_date_range: 2022-2022 (contemporaneous) 2020-2022 (future prediction)
   * Supporting_study_context: Providence St Joseph Health System, seven states in the western United States
   * Object_variable_state: present (contemporaneous), new onset (future prediction)
   * Temporal_interval_qualifier: 2 years

## Resources
 
### Modes of Access 
  * Smart API: https://biothings.ncats.io/clinical_risk_kp
  * TRAPI: https://api.bte.ncats.io/v1/smartapi/d86a24f6027ffe778f84ba10a7a1861a/query
  * Ranking Agent: [ARAGORN](https://github.com/NCATSTranslator/Translator-All/wiki/Ranking-Agent)
  * Exploring Agent: [BioThings Explorer](https://github.com/NCATSTranslator/Translator-All/wiki/Exploring-Agent)
  * Expander Agent: [ARAX](https://github.com/NCATSTranslator/Translator-All/wiki/Expander-Agent)

### Knowledge Sources Accessed 
* Providence Health Service EHRs




