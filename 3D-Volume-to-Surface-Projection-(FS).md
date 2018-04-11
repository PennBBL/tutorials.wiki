Author: Lauren Beard | Date: 10 April 2018 | Replicator: ***

### Goal
Project a 3D volume to the surface.

### Published examples
****

### Input data
Input for this analysis consists of the subject-space functional images. It further requires that FreeSurfer have been run on the subjects.

Path to example input data: ```****```

### Code

Code location: ```/data/joy/BBL/tutorials/code/vol2surf/```
* Code to run analysis: ```/data/joy/BBL/tutorials/code/vol2surf/vol2surf.sh```

Code functions:
1.	bbregister: co-register functional image to freesurfer T1 native structural volume
2.	mri_surf2vol: project volume to freesurfer native surface
3.      mri_surf2surf: re-sample from freesurfer native surface to freesurfer fsaverage5 atlas surface

### Output
Model output folder:
```
./coreg:
80199_coreg.log       fs_ep2struct_fsl.dat.log      fs_ep2struct_fsl.dat.mincost  fs_ep2struct_fsl.dat.sum
fs_ep2struct_fsl.dat  fs_ep2struct_fsl.dat.log.old  fs_ep2struct_fsl.dat.param

./surf:
80199_projection.log  lh_alff_vol2surf.mgh  lh_fs5_alff_vol2surf.mgh  rh_alff_vol2surf.mgh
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