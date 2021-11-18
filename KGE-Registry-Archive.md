Back to [SRI Home Page](https://github.com/NCATSTranslator/Translator-All/wiki/Standards-and-Reference-Implementation-(SRI))

# Knowledge Graph Exchange (KGE) Archive and Registry Working Group

The NCATS Biomedical Translator Consortium has a goal to share knowledge graphs in the form of [KGX formatted Knowledge Graph files](https://github.com/biolink/kgx/blob/master/specification/kgx-format.md), indexed in a global registry with agreed upon [Translator Registry metadata](https://github.com/NCATSTranslator/TranslatorArchitecture/blob/master/RegistryMetadata.md).

A key component of this goal is projected to be an implementation of a [Translator Archive API](https://raw.githubusercontent.com/NCATSTranslator/Knowledge_Graph_Exchange_Registry/master/kgea/api/kgea_api.yaml) web service wrapping a NCATS-hosted shared common archive of such knowledge graphs hosted on suitable NCATS endorsed cloud computing infrastructure. This archive maintains and publishes KGE file metadata to the Translator SmartAPI Registry, which indexes these resources.

The implementation of the Archive is detailed in the [Knowledge Graph Exchange Archive Github Repository](https://github.com/NCATSTranslator/Knowledge_Graph_Exchange_Registry).

As of July 2021, a NCATS Translator-hosted production instance of the Archive is now hosted at **https://archive.translator.ncats.io**. 

Access to the archive requires a user account, which which must be created upon request by NCATS or the site administrator.