**Author:** Robert Jirsaraie

**Date:** November 6th, 2017

**Replicator:** Adam Pines

**Published Examples:** To Be Expected 


##  Goal

The Voxel Wrappers are a standardized way of performing statistical analysis, which are useful because they allow for better 
documentation and reproducibility. By using this wrapper you can have a record of what analyses were conduct and what data was included. 


## Required Input

All of the data that will be analyzed should be inputed into the wrapper, consisting of two separate files:

1.  CSV file: `/data/joy/BBL/tutorials/exampleData/roiWrapper/n118_Demo+ARI+QA_20171103.rds`

The variables in this CSV file will be encrypted as the response variables, and should contain only the neuroimaging data that consists of regional values (GMD/CT/VOL).

Note: If a single variable is missing more than half of the values then the wrapper will not compute and the output will not be produced. If you encounter this error it is advised that you remove those incomplete variables, which has been done using the following script. (`/data/joy/BBL/projects/jirsaraieStructuralIrrit/scripts/jirsaraieStructuralIrritScripts/JLF/reduceGMD.R`) 

2. RDS file: `/data/joy/BBL/tutorials/exampleData/roiWrapper/n118_Demo+ARI+QA_20171103.rds`

Contains all of the data that is not neuroimaging, including the demographics, psychometrics, and quality assurance. For details about how to compute the RDS file , refer to the "GenerateRDS.R" section below.




## Example Call

## Output 