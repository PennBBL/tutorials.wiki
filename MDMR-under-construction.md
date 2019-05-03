- **Author:** Erica Baller
- **Date:** 03/05/2019
- **Replicator:** TBD
- **Goal:** To run multivariate distance matrix regression based on Azeez's scripts. 

# Setup files
1. Create a **modelfile**
  - This is a .csv with the subjectID(BBLID or SCANID), and all covariates
2. Create a **subjectlist**
  - Contains paths to each individual's time series in the _SAME ORDER_ as the modelfile

# Modify Script
1. Copy </cbica/projects/GURLAB/projects/pncitc/scripts/network/cwas_mdmr_network.R> into your local directory
2. Change the following variables in the file
  - [YOUR MODELFILE] - full path to your **modelfile**
  - [YOUR SUBJECTLIST] - full path to your **subjectlist***
  - [YOUR FORMULA] - this is the analysis you'd like to run (example "~group+age+sex")
  - [YOUR FACTOR2PERM] - which factor in your model you'd like to permute on (example: group)
  - [YOUR nperm] - number of permutations (example: 15,000.  Default is 499)
  - [OUTPUT] - csv you would like results saved to (will be written as p or z values)
3. Save R script

# Run
1. Within R, run script
2. Results (p values or z values) will be in output csv


