# Translator Ordering Score

# Description

The Translator Ordering Score is computed using the concepts of fuzzy measures and the fuzzy integral namely, the [Sugeno Integral](https://en.wikipedia.org/wiki/Sugeno_integral). The fuzzy integral is a method from [Fuzzy Set Theory](https://www.researchgate.net/profile/Hans-Juergen-Zimmermann/publication/226636095_Fuzzy_set_theory/links/5767e44508ae421c448dc8bc/Fuzzy-set-theory.pdf). The main steps summarizing the computation are listed below:
The Sugeno Integral uses as input the scores and the importance values for the set of values one wants to aggregate. It is computed by ordering the values and importance based on how high the scores are. For this purpose, it creates subsets combining the values differently depending on the scores received. The technique we used to compute the importance value of different subsets is based on the [fuzzy measure](https://en.wikipedia.org/wiki/Fuzzy_measure_theory).

1. Defining the fuzzy measure: The fuzzy measure (also called lambda measure) is used to assign importance to different subsets of the input space. It is represented by a function that takes subsets of input space as inputs and outputs their corresponding fuzzy values.

2. Evaluating Fuzzy Sets: Each input criterion is represented as a fuzzy set, which captures the uncertainty and vagueness associated with it. These fuzzy sets are characterized by membership functions that describe the degree of membership of each element in the input space to the fuzzy set.

3. Combining the Fuzzy Sets: For each input criterion, the fuzzy measure is used to combine the fuzzy sets. This combination process incorporates the importance weights assigned by the fuzzy measure to each fuzzy set.

4. Calculation of Aggregated Result: The Sugeno score is calculated by combining individual fuzzy sets by computing the maximum of minimums between the ordered set of a fuzzy set's membership value and the score of the contributing factor in the input.

For further details and reading please refer to the following sources below:
1. [Video Tutorial](https://www.youtube.com/watch?v=467iAANUTvw) 
2. [Ayub, Muhammed (2009) - Choquet and Sugeno Integral] (https://www.diva-portal.org/smash/get/diva2:833444/FULLTEXT01.pdf) 