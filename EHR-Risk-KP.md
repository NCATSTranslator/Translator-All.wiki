# EHR Clinical Risk KP
[Back to Home](https://github.com/NCATSTranslator/Translator-All/wiki)


The EHR Clinical Risk KP is created and maintained by the [Multiomics Provider](https://github.com/NCATSTranslator/Translator-All/wiki/Multiomics-Provider) team from the Institute for Systems Biology in Seattle, WA. Through a partnership with Providence/Swedish Health Services and Institute for Systems Biology, we are able to access nearly 20 million EHRs from patients spanning 8 states in the Western US, including Washington, Oregon, Alaska, California, Montana, Idaho, New Mexico and Texas. We have used these records to train multiple, interpretable machine learning models which are then connected into one large Knowledge Graph with directed edges pointing from the model's features to the model's outcomes. 

## Building The Knowledge Graph

### The Models

As explained above, we use machine learning on EHRs to create interconnected models of disease outcomes, medication usage and laboratory results. For simplicity, we binarize all of these variables, where 1 indicates the presence of a disease or medication and 0 indicates no such disease or medication. To handle continuous laboratory results, we use standard references ranges to specify whether a particular result is high, low or neither. As such we split each lab into two features: lab_high and lab_low where he specification of (1,0) or (0,1) indicates the lab result was high or low respectively, while "normal" (as defined by the reference ranges) and lack of lab result are mapped to (0,0).

For simplicity and interpretability we use Logistic Regression models, which fits a probability distribution over the binary outcomes as a sigmoid function:

<img src="https://github.com/NCATSTranslator/Translator-All/files/6379667/P.y.1._bm_theta_.pdf" width=230>

where the coefficients  <img src="https://github.com/NCATSTranslator/Translator-All/files/6379809/bm_theta.pdf" width=10>  are found by minimizing the cross entropy or maximizing the log-likelihood of the data. These coefficients offer a nice interpretation as the rate at which the sigmoid jumps from 0 to 1 along each feature's direction i.e. the "steepness" of the S of the sigmoid, while <img src="https://github.com/NCATSTranslator/Translator-All/files/6379840/bm_theta.-1.pdf" width=30> gives a characteristic scale over which the sigmoid function will change from 0 to 1, i.e. the "width" of the S of the sigmoid. Our EHR Clinical Risk KG uses these coefficients as edge weights with edge predicate "associated_with_risk_for". The sign of the coefficient determines if the risk is increasing or decreasing, based on whether the sigmoid is increasing or decreasing along that particular feature direction. Namely, positive coefficients are associated with increased risk (due to the minus sign in the exponential in the denominator of the sigmoid), while negative is associated with decreased risk for. 

However, these nice interpretations must be used with caution within our EHR Clinical Risk KP. The center of the sigmoid along any feature direction depends on the values (and signs) of all the other coefficients, as well as the subset of features that a particular patient has. So a large coefficient, despite having a very rapid change from 0 to 1, might not increase the risk of a particular patient if the center of the sigmoid in that direction is at a large, positive value. 


### The Graph

We currently have two versions of our KG integrated into Translator. 

#### EHR Clinical Risk KG v1.0

The first version of our KG includes [INSERT #] diseases and [INSERT #] medications, indicated by a binary 1, 0 for whether they are present in a person's medical history or not. To include temporal information about our risk model, we split each patient's medical history into two separate data sets based on the date at which a given outcome was observed. For example, if patient X was diagnosed with disease D on January 1st 2021, then we would collect their medical history prior to that date. This allows some semblance of temporal information to be present, even if the model is not directly causal.

For each disease and medication, we first filter the features by using a chi-squared feature selector to obtain the most pertinent features, then we use those that subset to train the model. Finally, we pick the 200 largest coefficients (by magnitude) to include in the KG. 

**KG Properties**
* Disease nodes use MONDO Disease Ontology (MONDO) or Human Phenotype Ontology (HPO)identifiers, depending on the nature of the disease.
* Medication nodes use CHEMBL or CHEBI identifiers, depending on the nature of the medication
* Edge weights are given by <img src="https://github.com/NCATSTranslator/Translator-All/files/6379809/bm_theta.pdf" width=10> as explained above.
* Edge predicates are "associated_with_increased_risk_for" if the coefficient is positive and "associated_with_decreased_risk_for" if the coefficient is negative. 



# NOT DONE YET

**Modes of Access** 
  * [Smart API](https://biothings.ncats.io/clinical_risk_kp)
  * [TRAPI](https://api.bte.ncats.io/v1/smartapi/1bef5ecbb0b9aee90023ce9faa2c8974/query)
  * Ranking Agent: [AARAGORN](https://github.com/NCATSTranslator/Translator-All/wiki/Ranking-Agent



* _Guide for user on how to open an issue and find current issues to avoid duplicate issues_
* _How to build your own instance for NCATS Deployment pipeline_


**Use Cases**- (Several use cases and detailed curl commands to retrieve the results using the most current Translator standards (eg: TRAPI, biolink, Architecture Principles) (with any that are NOT using these standards marked as such) Please store these use cases in the NCATS Translator Testing Repo and provide a link to the use cases in this wiki page.)
* _Link_
* _Link_

**Knowledge Sources Accessed** - (List the knowledge sources that your tools ingest). See example below.
* _BigGIM and BigCLAM_
* _Columbia Open Health Data_

**Source Code** - (include links to your source code). See example below
* _Jupyter notebook_
* _Code file_

**External Documentation** (List of urls for documentation sites). See example below. 
* _https://www.imdb.com/title/tt0484244/_


