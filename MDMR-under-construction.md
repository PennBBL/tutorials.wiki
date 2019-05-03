- **Author:** Erica Baller
- **Date:** 05/03/2019
- **Replicator:** TBD
- **Goal:** To run multivariate distance matrix regression based on Azeez's scripts. 

# Setup files
1. Create a **modelfile**
  - This is a .csv with the subjectID(BBLID or SCANID), and all covariates
2. Create a **subjectlist**
  - Contains paths to each individual's time series in the _SAME ORDER_ as the modelfile

# Run Script
1. Call: /cbica/projects/GURLAB/tutorial/mdmr/cwas_mdmr_network.R -m [YOUR MODELFILE] -r [YOUR FORMULA] -s [ YOUR SUBJECT LIST] -p [NUMBER of PERMUTATIONS] -f [FACTOR2PERM] -o [FULL PATH TO OUTPUT DIRECTORY]

2.  Summary of arguments:
  - [YOUR MODELFILE] - full path to your **modelfile***
  - [YOUR SUBJECTLIST] - full path to your **subjectlist***
  - [YOUR FORMULA] - this is the analysis you'd like to run (example "~group+age+sex")
  - [YOUR FACTOR2PERM] - which factor in your model you'd like to permute on (example: group)
  - [YOUR nperm] - number of permutations (example: 15,000.  Default is 499)
  - [OUTPUT] - csv you would like results saved to (will be written as p or z values)


# Sample Data:
1. MODELFILE - /cbica/projects/GURLAB/tutorial/mdmr/sample_data/model.csv
2. SUBJECTLIST - /cbica/projects/GURLAB/tutorial/mdmr/sample_data/subjlist.csv
3. timeseries data - /cbica/projects/GURLAB/tutorial/mdmr/sample_data/timeseries

# Sample Call
cwas_mdmr_network.R -m /cbica/projects/GURLAB/tutorial/mdmr/ -r ~logk+age+sex -s /cbica/projects/GURLAB/tutorial/mdmr/sample_data/subjlist.csv -p 15000 -f logk -o /cbica/projects/GURLAB/[your_directory]


