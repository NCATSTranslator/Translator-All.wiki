# SRI Novelty Score

# Description

This code computes the novelty score for the results obtained for a 1-H response.
At the first step, the results are distinguished into so called ''known’’ whose resource_id is among inferring sources of 'infores:aragorn', 'infores:arax', 'infores:biothings-explorer', 'infores:improving-agent', 'infores:robokop' otherwise is called  ''unknown’’.
To calculate the Novelty Score of each drug entity three factors if FDA Approval Status, Recency and Molecular Structure similarity of the drug are incorporated. 

1.	FDA Approval Status:
a.	The [Evidence-Provenance-Confidence](https://github.com/NCATSTranslator/Evidence-Provenance-Confidence-Working-Group) (EPC) attributes of the drug entity is extracted to check its FDA Approval Status. The drug is either FDA approved or not (including different FDA drug stages) assigned to be 0 and 1, respectively. 

2.	Recency:
a.	The list PMID/PMC-ID of publications associated to each drug are collected from the EPC attributes where attribute_type_id is among 'biolink:publications' or 'biolink:Publication' or 'biolink:publication'.
b.	The PMID/PMC-ID are sent to the API of Text Mining Provider KP returning the publishing date for each publication. 
c.	The number of publications and age of oldest publication each in a form of Sigmoid function together give recency for each drug entity. The recency is a floating number between 0 and 1 so that a very recent drug would have the recency of 1.

3.	Molecular Structure Similarity:
a.	Molecular similarity is a pervasive concept in chemistry, it is essential to many aspects of chemical reasoning and analysis. It computes a drug entity’s pairwise structure similarity to prior drug entities. 
b.	The drug entity’s ID is sent to the API of Molecular Data Provider KP to extract the Simplified Molecular-Input Line-Entry system (SMILE)
c.	The RDKI (open-source Cheminformatics software) is used to calculate the pairwise similarity between two drug entities by calculating the Jaccard coefficient. Finally, the global similarity in our study would be the highest similarity score between the target drug entity against the other existing ''known’’ drugs. The similarity score is a floating number between 0 and 1 where 1 represents the score between two completely similar molecules.
...