**Original Source:** SRI Answer Appraiser

**Description:** The SRI Answer Appraiser provides the ARS with the input needed to calculate an overall score for a Translator result. The input consists of three factors: a [confidence score](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Confidence-Score), a [novelty score](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Novelty-Score), and a [clinical evidence score](https://github.com/NCATSTranslator/Translator-All/wiki/SRI-Clinical-Evidence-Score).

The SRI Answer Appraiser is given a complete message from the ARS and computes the inputs listed above for each result. It can be called synchronously or asynchronously at the `get_appraisal` and `async_get_appraisal` endpoints respectively.

**Example edge:**

**URL:** 
A working example of the API docs can be found [here](https://answerappraiser.ci.transltr.io/docs#/).
The complete code can be found [here](https://github.com/TranslatorSRI/answer-appraiser/tree/master).