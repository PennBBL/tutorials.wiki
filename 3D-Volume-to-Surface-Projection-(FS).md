Author: Lauren Beard | Date: 14 May 2018 | Replicator: Graham Baum

### Goal
Project a 3D volume to the surface (fsaverage5) using FreeSurfer. 


_**IMPORTANT NOTE**_: If the final transformation file discussed below is incorrect, the surface projection will be **very wrong.** A correct transform is required for proper image orientation. Always double check your surfaces against the original image.

### Input data
Input for this analysis consists of a csv containing bblid, datexscanid, path to the subject-space functional image to be projected, and path to the subject-specific seq2struct coreg .mat file (as well as the associated reference and target images). It further requires that FreeSurfer have been run on the subjects.

Path to example input data: ```/data/joy/BBL/tutorials/exampleData/vol2surf/```
* input csv: `subjList.csv`
* reference volume: `99862_*x3972_referenceVolume.nii.gz`
* target volume: `99862_*x3972_targetVolume.nii.gz`

### Code

Code location: ```/data/joy/BBL/tutorials/code/vol2surf/```
* `vol2surf_wrapper.sh`: submits the job to the grid
* `vol2surf.sh`: converts the transform matrix (lta_convert), projects the volume to the surface (mri_vol2surf), and resamples the surface to fsaverage5 space (mri_surf2surf)
* `transformMatrix.R`: transforms the matrix from BBL orientation to freesurfer orientation

Submit code:

    ./vol2surf_wrapper.sh -i /data/joy/BBL/tutorials/exampleData/vol2surf/subjList.csv -s /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/ -o /home/lbeard/vol2surf

Required flags:
* -i: input csv consisting of bblid, datexscanid, `/path/to/functional/image`, `/path/to/bold/directory` (home to .mat coreg file, reference volume, and target volume)
* -s: `/path/to/freesurfer/processed/data`
* -o: `/path/to/output/directory`

### Output
Model output folder:
```
99862_*x3972_lh_fs5_surf.mgh           99862_*x3972_projection.log
99862_*x3972_lh_surf.mgh               99862_*x3972_rh_fs5_surf.mgh
99862_*x3972_matrixFinalTransform.dat  99862_*x3972_rh_surf.mgh
```

### Visualize output

How to view the output:
* Load the overlay onto surface of choice (in this case, the pial brain):
```freeview -f /share/apps/freesurfer/6.0.0/subjects/fsaverage5/surf/rh.pial:overlay=func_rhCheck_fs5_vol2surf.mgh -viewport 3d```
* Adjust the thresholding using the "Configure" button under the "Overlay" section to 0-1000. This should match the `fslview /data/joy/BBL/tutorials/exampleData/vol2surf/*rhMFG.nii.gz` image (highlighted RH MFG) with the same 0-1000 setting.
* There are a number of other surfaces available, including inflated, white, etc.

Notes:

The output of this tutorial should be a "blank" (all red) left hemisphere surface projection, and a "MFG-highlighted" (in yellow) right hemisphere. This represents the functional image, in which the RH MFG has been multiplied by 1000.

Screenshots:
* functional image: `/data/joy/BBL/tutorials/exampleData/vol2surf/functional_volume.png`
* right hemisphere: `/data/joy/BBL/tutorials/exampleData/vol2surf/rh_projection.png`
* left hemisphere: `/data/joy/BBL/tutorials/exampleData/vol2surf/lh_projection.png`