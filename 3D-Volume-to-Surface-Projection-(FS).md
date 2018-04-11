Author: Lauren Beard | Date: 10 April 2018 | Replicator: ***

### Goal
Project a 3D volume to the surface.

### Published examples
Righart R, Schmidt P, Dahnke R, Biberacher V, Beer A, Buck D, et al. (2017) Volume versus surface-based cortical thickness measurements: A comparative study with healthy controls and multiple sclerosis patients. PLoS ONE 12(7): e0179590. https://doi.org/10.1371/journal.pone.0179590

### Input data
Input for this analysis consists of the subject-space functional images. It further requires that FreeSurfer have been run on the subjects.

Path to example input data: ```****```

### Code

Code location: ```/data/joy/BBL/tutorials/code/vol2surf/```
* Code to run analysis: ```/data/joy/BBL/tutorials/code/vol2surf/vol2surf.sh```

Code functions:
1. bbregister: co-register functional image to freesurfer T1 native structural volume
2. mri_surf2vol: project volume to freesurfer native surface
3. mri_surf2surf: re-sample from freesurfer native surface to freesurfer fsaverage5 atlas surface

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