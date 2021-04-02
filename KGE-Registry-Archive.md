Back to [SRI Home Page](https://github.com/NCATSTranslator/Translator-All/wiki/Standards-and-Reference-Implementation-(SRI))

# Knowledge Graph Exchange (KGE) Archive and Registry Working Group

The NCATS Biomedical Translator Consortium has a goal to share knowledge graphs in the form of [KGX formatted Knowledge Graph files](https://github.com/biolink/kgx/blob/master/data-preparation.md), indexed in a global registry with agreed upon [Translator Registry metadata](https://github.com/NCATSTranslator/TranslatorArchitecture/blob/master/RegistryMetadata.md).

A key component of this goal is projected to be an implementation of a [Translator Archive API](./kgea/api/kgea_api.yaml) web service wrapping a NCATS-hosted shared common archive of such knowledge graphs hosted on suitable NCATS endorsed cloud computing infrastructure. This archive will maintain and publish KGE file metadata to the Translator SmartAPI Registry, which will index these resources.

For full details about the "Work-in-Progress" for the implementation of the Archive, see the [Knowledge Graph Exchange Archive](https://github.com/NCATSTranslator/Knowledge_Graph_Exchange_Registry) Github repository.

The Archive is not yet publicly online but will likely have an online host name something like **https://kge.translator.ncats.io** once it goes public. 