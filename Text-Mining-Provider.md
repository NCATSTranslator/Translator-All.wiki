[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description
The Text Mining Provider provides multiple KPs to the Translator ecosystem that are derived from information mined from the available biomedical literature. The underlying natural language processing pipelines identify mentions of biomedical concepts in scientific text as well as assertions of relations between concept. Assertions of the relations are served by the `Text-mined assertion KP`. The concept mentions are also used to compute various literature cooccurrence metrics, which are made available through the `Literature cooccurrence KP`.

## Team contacts
Bill Baumgartner <william . baumgartner AT cuanschutz . edu>

# Knowledge Providers

[Text-mined assertion KP](https://github.com/NCATSTranslator/Translator-All/wiki/Text%E2%80%90mined-assertion-KP): Provides text-mined assertions between pairs of entities grounded to biomedical ontologies/terminologies. Node types include chemicals/drugs, diseases/phenotypes, and genes/proteins. Predicates are modeled using Biolink qualifiers and serve to represent the following relationships: treats, causes_or_contributes_to, positively_regulates, and negatively_regulates.

[Literature cooccurrence KP](https://github.com/NCATSTranslator/Translator-All/wiki/Literature-Cooccurrence-KP): Provides links between pairs of biomedical entities that have been mentioned together in the biomedical literature. Six different cooccurrence metrics are computed on four different document levels, e.g., abstract, paragraph, sentence, title.

