[**Back to Home**](https://github.com/NCATSTranslator/NCATSTranslator.github.io/wiki)

## Pharmacotherapy DB Overview

PharmacotherapyDB is a catalog of medical indications between small molecule compounds and complex human diseases. We created the resource as part of our network-based drug repurposing project. However, PharmacotherapyDB is designed to be broadly applicable as a gold standard of drug indications for computational approaches. The catalog adheres to pathophysiological principals first. Therefore, the catalog includes indications with a poor risk–benefit ratio that are rarely used in the modern clinic.

PharmacotherapyDB differentiates between disease-modifying and symptomatic treatments. Each indication has been reviewed by multiple physicians. We use standardized vocabularies (the [Disease Ontology](http://disease-ontology.org/) and [DrugBank](http://www.drugbank.ca/)) to facilitate data integration.

### Indications were classified by physician curators into three categories:

DM -- disease modifying
SYM -- symptomatic
NOT -- non-indication
This initial release contains 97 diseases and 601 drugs. Between these drug–disease pairs, there are 755 disease-modifying therapies, 390 symptomatic therapies, and 243 non-indications. Read more about the initial release [on Thinklab](http://doi.org/10.15363/thinklab.d182). The [catalog](https://github.com/dhimmel/indications/blob/gh-pages/catalog) data is available in catalog and on [figshare](https://doi.org/10.6084/m9.figshare.3103054).


* Technical Guide to Pharmacotherapy DB - 

All original content in this repository is released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Please also abide by the licenses of the sources if using their data. The Disease Ontology is released under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). DrugBank [requires permission](https://github.com/dhimmel/integrate/blob/145810796f0729d1ed5255bcb83c658490a198f9/licenses/custom/DrugBank.md) for commercial reuse. LabaledIn data is [public domain](https://github.com/dhimmel/integrate/blob/145810796f0729d1ed5255bcb83c658490a198f9/licenses/custom/LabeledIn.txt). MEDI and PREDICT data are [CC BY-NC-SA 3.0](http://creativecommons.org/licenses/by-nc-sa/3.0/deed.en_US). EHRLink data was [retrieved from](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3422843/#__sec21title) PubMed Central and does not specify a license.

Disclaimer: The repository is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the repository or the use or other dealings in the repository.

**Source Code** 
https://github.com/dhimmel/indications