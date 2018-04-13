Author: Lauren Beard | Date: 10 April 2018 | Replicator: Graham Baum

### Goal
Project a 3D volume to the surface using FreeSurfer. 

### Input data
Input for this analysis consists of the subject-space functional images and a basic identifier csv. It further requires that FreeSurfer have been run on the subjects.

Path to example input data: ```/data/joy/BBL/tutorials/exampleData/vol2surf/80199_*x2637_example.nii.gz```,
```/data/joy/BBL/tutorials/exampleData/vol2surf/subjList.csv```

### Code

Code location: ```/data/joy/BBL/tutorials/code/vol2surf/```
* Code to run analysis: ```/data/joy/BBL/tutorials/code/vol2surf/vol2surf.sh```

Code functions:
1. bbregister: co-register functional image to freesurfer T1 native structural volume  
{@lbeard-- check to see if we can use the existing coregistration so we don't have to calculate a new one-- can we convert the .mat to a .dat? Do we need a .dat or can we simply move the functional image to T1 space and work from there?}
2. mri_vol2surf: project volume to freesurfer native surface
3. mri_surf2surf: re-sample from freesurfer native surface to freesurfer fsaverage5 atlas surface

Code notes:
* bbregister creates a .dat (matrix) file that tells an image how to get from the functional space to freesurfer’s conformed space (i.e., the 256x256x256 1x1x1mm space of orig.mgz). The orig.mgz file lives in ```/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/${bblid}/${datexscanid}/mri/``` for each subject.
* More information about each of these functions is available on the command line using: "command --help"

### Output
Model output folder:
```
./coreg:
80199_coreg.log       fs_ep2struct_fsl.dat.log      fs_ep2struct_fsl.dat.mincost  fs_ep2struct_fsl.dat.sum
fs_ep2struct_fsl.dat  fs_ep2struct_fsl.dat.log.old  fs_ep2struct_fsl.dat.param

./surf:
80199_projection.log  lh_vol2surf.mgh  lh_fs5_vol2surf.mgh  rh_vol2surf.mgh  rh_fs5_vol2surf.mgh
```

### Additional Information
How to view the output:
* Load the overlay onto surface of choice (in this case, the inflated brain):
```freeview -f /share/apps/freesurfer/5.3.0/subjects/fsaverage5/surf/lh.inflated:overlay=lh_fs5_vol2surf.mgh -viewport 3d```
* Adjust the thresholding using the "Configure Overlay" button under the "Surfaces" tab (this can be used to compare the overlay to the same image opened using fslview).