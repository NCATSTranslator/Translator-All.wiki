# Translator Ordering Score

# Description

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