Author: Lauren Beard

Date: 20 November 2017

Replicator: Graham Baum

## Goal
The following tutorial goes through our BBL-specific method of running FreeSurfer vertex-wise analyses. 
The notation we use here is y=X*beta, where y is the vector observed data (e.g., thicknesses for each subject at a vertex), X is the known design matrix (e.g., gender, age), and beta is the vector of unknown parameter estimates (PEs). The interpretation of the PEs will depend upon how X is constructed. A Null Hypothesis (H0) is constructed with a contrast matrix C. Inferences are drawn by testing whether the value gamma=Cb is zero.

Published examples: **include the SES paper here**,

Input data: Input for this analysis consists of a singular CSV file containing bblid and the variables to be included in the linear model.

Path to example input data: ```/data/joy/BBL/tutorials/exampleData/fsGLM/n20_fsGLM_demos.csv```

Code: /data/joy/BBL/tutorials/code/fsGLM.

Syntax: how do you call the command(s)? In what sequence? Should provide an example of calling the code using the example data.

Output: simple but comprehensive description of the output, again with examples from the example data. Output generally should not be stored in the tutorials folder. Users should test code in their home or project directory.