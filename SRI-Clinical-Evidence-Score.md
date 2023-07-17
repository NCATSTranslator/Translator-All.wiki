# SRI Clinical Evidence Score

# Description

The SRI Clinical Evidence Score provides an indication of the degree to which observational clinical evidence (electronic health record data, clinical research study data) supports a given Translator result in response to the question: what drugs may treat disease X? The clinical evidence is derived from three Translator Clinical Knowledge Providers: [Columbia Open Health Data](https://github.com/NCATSTranslator/Translator-All/wiki/COHD-KP), the [Integrated Clinical and Environmental Exposures Service](https://github.com/NCATSTranslator/Translator-All/wiki/Exposures-Provider-ICEES), and [Multiomics EHR Risk Provider](https://github.com/NCATSTranslator/Translator-All/wiki/EHR-Risk-KP). Each of these knowledge providers exposes observed associations between drug prescriptions or administrations and disease diagnoses, although the precise meaning and derivational method of those associations varies by provider.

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


A cap of 10 is imposed on the |log_odds_ratio| for each clinical knowledge provider in order to avoid skewing the overall score due to extremely high log_odds_ratio values, which are uncommon and often reflect very large sample sizes. Finally, the overall score is normalized [0,1] using the `arc tangent` function.