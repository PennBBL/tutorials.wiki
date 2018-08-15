**Author**: Antonia Kaczkurkin  
**Date**: 08/15/2018   
**Replicator**:   
**Goal**: To calculate inverse probability weights (as an alternative to matching). Inverse probability weighting (IPW) is a statistical technique for balancing two groups on the specified covariates (e.g., age and sex). Unlike exact matching, which discards unmatched subjects, IPW will retain all subjects but assigns them a weight to account for discrepancies between the groups. This is especially helpful when you have more patients than controls in your data and you do not want to discard unmatched patients. 

## Calculate Inverse Probability Weights
Use the script "" to calculate the inverse probability weights. This script will:  
1. Load an example dataset.  
2. Run a logistic gam model with your covariates as predictors of your group variable. The group variable should be coded as 0 = healthy control, 1 = patient.  
3. Extract the predicted values from the gam model; type = "response" gives the predicted probabilities.  
4. Calculate the predicted probability scores as . The group variable has to be binary numeric (not a factor) for these calculations to work.

subjData_noNAs$ps.scores <- subjData_noNAs$DepAnxTd*subjData_noNAs$ps.fits + (1-subjData_noNAs$DepAnxTd)*(1-subjData_noNAs$ps.fits)

#Calculate the inverse probability weights
subjData_noNAs$ipweights <- 1/subjData_noNAs$ps.scores
