**Original Source:**  RTX-KG2 (Reasoning Tool X, Knowledge Graph Generation Two) 

**Description:** KG2 is the second-generation knowledge graph for the [ARAX](https://github.com/RTXteam/RTX) biomedical reasoning system. 
Knowledge sources: A list of knowledge sources, including descriptions of each, can be found [here](https://docs.google.com/spreadsheets/d/1drFbUdk0brRsnUtIFIjvTeV3d2zv8UYBaPR3T1tlJXI/edit?usp=sharing).

**Technical details:** This [Github repository](https://github.com/RTXteam/RTX-KG2) contains all of the code for building KG2 as well as all of the documentation about how to build, host, access, and use KG2. The KG2 build system produces knowledge graphs in a [Biolink model](https://biolink.github.io/biolink-model/) standard-compliant JSON format and in a tab-separated value (TSV) format that can be imported into a [Neo4j](https://neo4j.com/) graph database system. Through additional scripts in the ARAX kg2c subdirectory, the build system can produce a "canonicalized" knowledge graph where synonym concepts (nodes) are identified. Through additional scripts in the mediKanren subdirectory, the build system can produce an export of the KG2 knowledge graph that is suitable for importing into the [mediKanren](https://github.com/webyrd/mediKanren) biomedical reasoning system.

**Example edge:**

**URL:** https://github.com/NCATSTranslator/Translator-All/wiki/Expander-Agent 

**Issue Tracker**

Please use the GitHub [issues](https://github.com/RTXteam/RTX-KG2/issues) page for this project.

Wood, E.C., Glen, A.K., Kvarfordt, L.G. et al. RTX-KG2: a system for building a semantically standardized knowledge graph for translational biomedicine. BMC Bioinformatics 23, 400 (2022). https://doi.org/10.1186/s12859-022-04932-3

The preprint can be found at: [doi:10.1101/2021.10.17.464747](https://doi.org/10.1101/2021.10.17.464747)
