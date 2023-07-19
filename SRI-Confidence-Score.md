# SRI Confidence Score

# Description
 The SRI Confidence Score iterates through the results from multiple ARAs,
    If only a single score is non-zero the result is thresholded to be in [0,1-epsilon] 
    If a result has non-zero scores from multiple ARAs,
    then all the scores are added together and thresholded to be in [0,1]
    
   The epsilon value is set to 0.001
   The reasoning behind this scoring method is that not many ARAs agree on returning a non zero score for a drug.
   There is a also a small negative correlation between scores of different ARAs. For these reasons, it was concluded that if multiple ARAs 
   return a non-zero score for a drug after the [Drug Conflation](https://github.com/RTXteam/DrugConflator) process has taken it should be scored higher than if just a single ARA returns 
    a drug

   