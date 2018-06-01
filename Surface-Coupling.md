Author: Lauren Beard | Date: 31 May 2018 | Replicator: Graham Baum

### Goal
Conduct surface-based, locally-weighted regression using Simon Vandekar's method.

### Example References
Paper: Vandekar, S. N., Shinohara, R. T., Raznahan, A., Hopson, R. D., Roalf, D. R., Ruparel, K., … Satterthwaite, T. D. (2016). Subject-level Measurement of Local Cortical Coupling. NeuroImage, 133, 88–97. http://doi.org/10.1016/j.neuroimage.2016.03.002

Source code: [https://bitbucket.org/simonvandekar/coupling](https://bitbucket.org/simonvandekar/coupling)

### Input data

Input for this analysis consists of a csv that lists bblid/scanid: ```/data/joy/BBL/tutorials/exampleData/surfCoupling/subjList.csv```

It also requires that the subjects have been processed using freesurfer. Specifically, these files must be present:
```lh.sphere.reg  lh.sulc  lh.thickness  rh.sphere.reg  rh.sulc  rh.thickness``` The fsaverage5 directory must be present as well.

### Code

Code location: ```/data/joy/BBL/tutorials/code/surfCoupling```

Code descriptions:
* `coupling_v2.R`: a command line R program that estimates coupling for a given list of subjects. Flag options for the coupling job are listed at the top of this script.
    * While set for this tutorial, the scripts directory path may need to be changed for other projects. (line 41 & 75 -- commented where necessary)
* `kth_neighbors_v3.R`:run by coupling_v2.R and estimates the first k sets of nearest neighbors for each vertex for a particular template.
* `surfCoup_wrapper.sh`: wrapper script for `coupling_v2.R` and `kth_neighbors_v3.R`. It is in this script that the flags for the job are set (i.e. measures, fwhm, etc).
* `grid_submit.sh`: script that calls on `surfCoup_wrapper.sh` to run coupling. things to be manually changed in this script based on project: SUBJECTS_DIR, scripts, sublist, fwhm, `/path/to/wrapper`

Environment settings:
* **This code requires FS version 5.3** (it will not run on the updated version 6.0). To set the FS version: 
    1. Open your bash profile for editing (`gedit ~/.bash_profile`)
    2. Add the line `export FREESURFER_HOME=$CFNAPPS/freesurfer/5.3.0` to your FS settings. Make sure to comment out any other FS versions.
    3. Source your updated bash profile (`source ~/.bash_profile`)
    4. Make sure to switch back to the appropriate FS version after having completed this tutorial.
* Set your subjects directory to the appropriate path. In this case, run `export SUBJECTS_DIR=/data/joy/BBL/tutorials/exampleData/surfCoupling/`

Notes:
* If fwhm is set too low, not enough neighbors can be pulled to calculate coupling (will result in matrices of 0's).

Submit code:
`qsub -q himem.q -V -N nameOfYourJob ./grid_submit.sh`

### Output

Model output folder:
```
lh.coupling_coef_thickness_sulc.fwhm15.fsaverage5      lh.thickness.fsaverage5.mris_preproc.log
lh.coupling_coef_thickness_sulc.fwhm15.fsaverage5.asc  rh.sphere.reg
lh.sphere.reg                                          rh.sulc
lh.sulc                                                rh.sulc.fsaverage5.asc
lh.sulc.fsaverage5.asc                                 rh.sulc.fsaverage5.mgh
lh.sulc.fsaverage5.mgh                                 rh.sulc.fsaverage5.mris_preproc.log
lh.sulc.fsaverage5.mris_preproc.log                    rh.thickness
lh.thickness                                           rh.thickness.fsaverage5.asc
lh.thickness.fsaverage5.asc                            rh.thickness.fsaverage5.mgh
lh.thickness.fsaverage5.mgh                            rh.thickness.fsaverage5.mris_preproc.log
```

Output details:
* This code moves each surface file (thickness and sulcal depth) into fsaverage5 space (i.e. lh.sulc.fsaverage5.mgh ). It then computes thickness-sulc coupling at the surface and outputs these two files:
    * *h.coupling_coef_thickness_sulc.fwhm15.fsaverage5.asc: text file of surface coupling. can be loaded into R to for statistical analysis.
    * *h.coupling_coef_thickness_sulc.fwhm15.fsaverage5: freesurfer surface file to be used for visualization

### Visualize output

How to view the output:
* Load the overlay onto surface of choice (in this case, the pial brain):
```freeview -f /share/apps/freesurfer/5.3.0/subjects/fsaverage5/surf/lh.pial:overlay=lh.coupling_coef_thickness_sulc.fwhm15.fsaverage5```
* Screenshot of this image: `/data/joy/BBL/tutorials/exampleData/surfCoupling/lh.coupling_coef_thickness_sulc.fwhm15.fsaverage5.png`
* There are a number of other surfaces available, including inflated, white, etc.