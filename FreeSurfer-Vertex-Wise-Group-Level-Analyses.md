Author: Lauren Beard | Date: 20 November 2017 | Replicator: Graham Baum

### Goal
The following tutorial goes through our BBL-specific method of running FreeSurfer vertex-wise analyses. 
The notation we use here is y=X*beta, where y is the vector observed data (e.g., thicknesses for each subject at a vertex), X is the known design matrix (e.g., gender, age), and beta is the vector of unknown parameter estimates (PEs). The interpretation of the PEs will depend upon how X is constructed. A Null Hypothesis (H0) is constructed with a contrast matrix C. Inferences are drawn by testing whether the value gamma=Cb is zero.

### Published examples
**include the SES paper here**

### Input data
Input for this analysis consists of a singular CSV file containing bblid and the variables to be included in the linear model.

Path to example input data: ```/data/joy/BBL/tutorials/exampleData/fsGLM/n20_fsGLM_demos.csv```

### Code

Code location: ```/data/joy/BBL/tutorials/code/tutorials/fsGLM```
* Code to run analysis: ```fsGLM_tutorial.sh```
    * This is the only script that needs to be edited internally. Update the homedir path to your chosen directory.
* Design matrix file (called within analysis code): ```fsGLM_designMatrix.R```
* Generate screenshots of models: ```fsGLM_screenshots.sh```

### Command Syntax 

1. Create the concatenated input subject data and design files: ./```fsGLM_tutorial.sh```
2. Create screenshots: ```/data/joy/BBL/tutorials/code/tutorials/fsGLM/fsGLM_screenshots.sh``` ```/path/to/model/output``` lowerthresh,upperthresh contrast#


### Output
Model output folder:
```
C.dat                  cluster.id.p05fdr.asc   cluster.sig.p05fdr.mgh  cnr.mgh    gammavar.mgh
cluster.id.p01fdr.asc  cluster.id.p05fdr.mgh   cluster.sum.p01fdr.txt  F.mgh      maxvox.dat
cluster.id.p01fdr.mgh  cluster.sig.p01fdr.mgh  cluster.sum.p05fdr.txt  gamma.mgh  sig.mgh
```

Screenshot example:

![](http://www.neuranalysis.com/uploads/3/6/3/9/3639551/1471987919.jpg)


### Additional References
FreeSurfer tutorial: https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/GroupAnalysis
FreeSurfer PPT: http://ftp.nmr.mgh.harvard.edu/pub/docs/BostonMay2014/freesurfer.groupanalysis.pdf