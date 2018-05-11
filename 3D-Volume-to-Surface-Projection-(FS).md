Author: Lauren Beard | Date: 10 April 2018 | Replicator: Graham Baum

### Goal
Project a 3D volume to the surface using FreeSurfer. 

### Input data
Input for this analysis consists of 1) an input csv containing bblid, datexscanid, and path to the subject-space functional image to be projected, and 2) subject-specific seq2strcut coreg .mat file (and associated reference and target images). It further requires that FreeSurfer have been run on the subjects.

Path to example input data: ```/data/joy/BBL/tutorials/exampleData/vol2surf/```
* input csv: `subjList.csv`
* coreg file: `99862_*x3972_seq2struct.mat`
* reference volume: `99862_*x3972_referenceVolume.nii.gz`
* target volume: `99862_*x3972_targetVolume.nii.gz`

### Code

Code location: ```/data/joy/BBL/tutorials/code/vol2surf/```
* Code to run analysis: ```/data/joy/BBL/tutorials/code/vol2surf/vol2surf.sh```
* Note: the user should change the target directory to their output directory of choice

Code functions:
1. mri_vol2surf: project volume to freesurfer native surface
2. mri_surf2surf: re-sample from freesurfer native surface to freesurfer fsaverage5 atlas surface

Code notes:
* More information about each of these functions is available on the command line using: "command --help"

### Output
Model output folder:
```
99862_*x3972_matrixFinalTransform.dat  func_lhCheck_fs5_vol2surf.mgh  func_rhCheck_fs5_vol2surf.mgh
99862_*x3972_projection.log            func_lhCheck_vol2surf.mgh      func_rhCheck_vol2surf.mgh
```

### Additional Information
How to view the output:
* Load the overlay onto surface of choice (in this case, the inflated brain):
```freeview -f /share/apps/freesurfer/5.3.0/subjects/fsaverage5/surf/lh.inflated:overlay=lh_fs5_vol2surf.mgh -viewport 3d```
* Adjust the thresholding using the "Configure Overlay" button under the "Surfaces" tab (this can be used to compare the overlay to the same image opened using fslview).

Screenshots

![ALFF Image](https://drive.google.com/file/d/1jNyQLDL8Q8lmkf48uoy_Rv5TwpwjR_lp/view?usp=sharing)

![ALFF Surface Projection](https://drive.google.com/file/d/1FtC-EICV0KD9PYdlGo1xQ-SnKBgIkY4h/view?usp=sharing)