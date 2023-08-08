[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

# Description
Based on the [miniKanren](http://minikanren.org/) logic programming language for reasoning over Knowledge Graphs.
miniKanren is a family of Domain Specific Languages for logic programming.
The name kanren comes from a Japanese word (関連) meaning "relation".
The core miniKanren language is very simple, with only three logical operators and one interface operator.
The core language, using Scheme as the host language, is described in this [short, interactive tutorial](http://io.livecode.ch/learn/webyrd/webmk).

The mediKanren Reasoner goes beyond the standard miniKanren language with Datalog-like declarative database features, implemented in Greg Rosenblatt's [dbKanren](https://github.com/gregr/dbKanren) system.

The entire implementation is written in Racket, an offshoot of Scheme, which is a dialect of LISP.


## Team Contact:
Will Byrd (https://github.com/webyrd) (webyrd@uab.edu)

## mediKanren 2.0 Neo

Based on the [miniKanren](http://minikanren.org/) logic programming language for reasoning over Knowledge Graphs.

# Knowledge Providers Accessed

<!-- List of Translator Knowledge Providers Accessed --------------------------------------------->

Ingests KGX-formatted static knowledge graphs, originating from Knowledge Providers (KPs), into a locally-managed mediKanren knowledge graph repository.

* [KG2](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)
* [ROBOKOP]
* [TextMiningProvider](https://github.com/NCATSTranslator/Translator-All/wiki/Text-Mining-Provider)
* [Node Normalization](https://nodenormalization-sri.renci.org/docs)

# Source Code

* [![mediKanren](https://img.shields.io/github/stars/webyrd/mediKanren?label=mediKanren&style=social)](https://github.com/webyrd/mediKanren)
* [MediKanren BioLink interface on GitHub](https://github.com/webyrd/mediKanren/tree/master/biolink)

## Deployment

See [documentation on GitHub](https://github.com/webyrd/mediKanren#setup).


