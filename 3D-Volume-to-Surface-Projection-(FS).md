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

This folder contains preprocessed functional resting-state data for all subjects projected to the Freesurfer surface.  It also contains intermediary files and registrations needed for projecting to the surface.  See below for more details.

#**Overview of data processing workflow:**

This process is carried out to project ALFF images to the surface:

Next it underwent the following manipulations:

1.	Coregistration to freesurfer T1 native structural volume – Done with freesurfers bbregister
     
    	e.g. `$Project_Dir/data/func/**/coreg/fs_ep2struct_fsl.dat`

2.	Projection from volume to freesurfer native surfaces – done with mri_vol2surf
     
    	e.g. `$Project_Dir/data/func/**/surf/***.mgh`

4.	Resampling from freesurfer native surface to freesurfer fsaverage4 atlas surface – done with mri_surf2surf
     
    	e.g. . `$Project_Dir/data/func/**/surf/**`