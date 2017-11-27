**Author:** Robert Jirsaraie

**Date:** November 6th, 2017

**Replicator:** Adam Pines

**Published Examples:** To Be Expected 


##  Goal

The Voxel Wrappers are a standardized way of performing statistical analysis, which are useful because they allow for better 
documentation and reproducibility. By using this wrapper you can have a record of what analyses were conduct and what data was included. 


## Required Input

All of the data that will be analyzed should be inputed into the wrapper, consisting of two separate files:

1. **CSV file:** `/data/joy/BBL/tutorials/exampleData/roiWrapper/n20_jlfAntsCTIntersectionCT_20171108.csv`

The variables in this CSV file will be encrypted as the response variables, and should contain only the neuroimaging data that consists of regional values (GMD/CT/VOL).

Troubleshooting: If a single variable is missing more than half of the values then the wrapper will not compute and the output will not be produced. If you encounter this error it is advised that you remove those incomplete variables, which has been done using the following script.

Script: `/data/joy/BBL/projects/jirsaraieStructuralIrrit/scripts/jirsaraieStructuralIrritScripts/JLF/reduceGMD.R` 

2. **RDS file:**`/data/joy/BBL/tutorials/exampleData/roiWrapper/n20_Demo+ARI+QA_20171103.rds`

The variables in this RDS file will comprise of the predictors and should contain all of the data that is not neuroimaging, including the demographics, psychometrics, and quality assurance. To make an RDS file use the following script, which will essentially merge the data into one spreadsheet and define the nominal variables as factors.

Script: `/data/joy/BBL/tutorials/code/tutorials/roiWrapper/generateRDS_ROIWrapper.R`

## Example Call

To compute the analysis, use the "roiWrapperCall.sh" which will call the "gamROI.R" wrapper:

1. **roiWrapperCall.sh:** `/data/joy/BBL/tutorials/code/tutorials/roiWrapper/roiWrapperCall.sh`

Inside this script you must specify the path to the input files, output director, formula for analysis, subject to exclude based on a binary variable (T1exclude), and other options for analysis.

Troubleshooting: When inputing the formula for the analysis, do not include the method option as this will be automatically defined in the gamROI.R wrapper (method="REML"). Doing so will result in the output not being computed. 

2. **gamROI.R:** `/data/joy/BBL/tutorials/code/tutorials/roiWrapper/gamROI.R`

If everything in the first two steps goes correctly then you should not have to edit this wrapper.

**Example Call in roiWrapperCall.sh:** `Rscript /data/joy/BBL/tutorials/code/roiWrapper/gamROI.R -c $subjDataName -o $OutDirRoot -p ${input} -i $inclusionName -u $subjID -f $covsFormula -a $pAdjustMethod -r $residualMap -n 5`


## Output 

A CSV file will be output from the wrapper, and will contain the t-values, uncorrected p-values, and corrected p-values for each predictor included in the model. Note, only 19 subjects were included in this analysis as 1 was excluded from the quality assurance T1exclude variable.

**Results:** `/home/rjirsaraie/Testing/roiWrapper/n19_rds_n20_Demo+ARI+QA_20171108_inclusion_T1exclude_ROI_n20_jlfAntsCTIntersectionCT_20171108/gam_formula_sageatscank4_ari_total_ManualRating_sex_coefficients.csv`

