### HPO

**Website**: https://hpo.jax.org/app/

**High-level description of data source(s)**: The Human Phenotype Ontology (HPO) provides a standardized vocabulary of phenotypic abnormalities encountered in human disease. The HPO currently contains over 13,000 terms arranged in a directed acyclic graph and are connected by is-a (subclass-of) edges, such that a term represents a more specific or limited instance of its parent term(s). All relationships in the HPO are is-a relationships, i.e. simple class-subclass relationships. For instance, [Abnormal lens morphology](https://hpo.jax.org/app/browse/term/HP:0000517) is-a [Abnormal eye morphology](https://hpo.jax.org/app/browse/term/HP:0012372). The relationships are transitive, meaning that they are inherited up all paths to the root. [Phenotypic abnormality](https://hpo.jax.org/app/about/https:/hpo.jax.org/app/browse/term/HP:0000118) is the main subontology of the HPO and contains descriptions of clinical abnormalities. Additional subontologies are provided to describe inheritance patterns, onset/clinical course and modifiers of abnormalities.

**Example record**: ["Cataract"](https://hpo.jax.org/app/browse/term/HP:0000518) is-a "Abnormal lens morphology" (see Hierarchy section of the linked webpage).

**License/restrictions**: pasted from https://hpo.jax.org/app/license below:

> All of the following license restrictions apply to all files provided by the HPO project:
>
> 1. The HPO vocabularies, annotation files, tools and documentation are freely available.
> 2. The HPO is copyrighted to protect the integrity of the vocabularies, which means that changes to the HPO vocabularies need to be done by HPO developers. However, anyone can download the HPO and use the ontologies or other HPO files under three conditions:
>     * That the Human Phenotype Ontology Consortium is acknowledged and [cited](https://hpo.jax.org/app/citation) properly.
>     * That any HPO Consortium file(s) displayed publicly include the date(s) and/or version number(s) of the relevant HPO file(s).
>     * That neither the content of the HPO file(s) nor the logical relationships embedded within the HPO file(s) be altered in any way. (Content additions and modifications have to be suggested using our [issue tracker](https://github.com/obophenotype/human-phenotype-ontology/issues).) 
> 3. We suggest that you follow standard scientific citation practice if you use the HPO in publications.
> 4. Users of the HPO should add the following statement to their online presence. This service/product uses the Human Phenotype Ontology (version information). Find out more at http://www.human-phenotype-ontology.org We request that the HPO logo be included as well.