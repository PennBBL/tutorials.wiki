Author: Lauren Beard | Date: 10 April 2018 | Replicator: ***
### Goal
******

### Published examples
****

### Input data
Input for this analysis consists of ****

Path to example input data: ```****```

### Code

Code location: ```/data/joy/BBL/tutorials/code/tutorials/***```
* Code to run analysis: ```*****``

### Command Syntax 

1. 

### Output
Model output folder:
```
```

Screenshot example:

*************





###*Func:*

This folder contains preprocessed functional resting-state data for all subjects projected to the Freesurfer surface which are needed for running the IndiPar parcellation code.  It also contains intermediary files and registrations needed for projecting to the surface.  See below for more details on what’s been done to these data.

#**Overview of data processing workflow:**

I started by using the processed, denoised, unsmoothed resting-state functional data e.g. `/data/joy/BBL/studies/pnc/processedData/restbold/restbold_201607151621/100056/20101023x4008/regress/100056_20101023x4008_residualised.nii.gz`

Next it underwent the following manipulations before being input into the IndividualParcellation.sh script.

1.	Coregistration to freesurfer T1 native structural volume – Done with freesurfers bbregister
     
    	e.g. `$Project_Dir/data/func/100056/coreg/fs_ep2struct_fsl.dat`

2.	Projection from volume to freesurfer native surfaces – done with mri_vol2surf
3.	Smoothing with a 6mm FWHM on the surface – Done in same call of mri_vol2surf
     
    	e.g. `$Project_Dir/data/func/100056/surf/lh.sm6.residualised.mgh`

4.	Resampling from freesurfer native surface to freesurfer fsaverage4 atlas surface – done with mri_surf2surf
     
    	e.g. . `$Project_Dir/data/func/100056/surf/lh.fs4.sm6.residualised.mgh`

5.	Reshaping of the data matrix of e.g. lh.fs4.sm6.residualised.mgh from a nVerts x 1 x 1 x nVols matrix to a nVerts x nVols x 1 matrix – done with a matlab script `$Project_Dir/software/matlab/squeezeFuncSurf.m`
    
    	e.g. `$Project_Dir/data/func/100056/surf/lh.squeezed.fs4.sm6.residualised.mgh`