Author: Lauren Beard | Date: 31 May 2018 | Replicator: Graham Baum

### Goal
Conduct surface-based, locally-weighted regression using Simon Vandekar's method.

### Example References
Paper: Vandekar, S. N., Shinohara, R. T., Raznahan, A., Hopson, R. D., Roalf, D. R., Ruparel, K., … Satterthwaite, T. D. (2016). Subject-level Measurement of Local Cortical Coupling. NeuroImage, 133, 88–97. http://doi.org/10.1016/j.neuroimage.2016.03.002

Source code: [https://bitbucket.org/simonvandekar/coupling](https://bitbucket.org/simonvandekar/coupling)

### Input data

Input for this analysis consists of a csv that lists bblid/scanid: ```/data/joy/BBL/tutorials/exampleData/surfCoupling/subjList.csv```

It also requires that the subjects have been processed using freesurfer. Specifically, these files must be present:
```lh.sphere.reg  lh.sulc  lh.thickness  rh.sphere.reg  rh.sulc  rh.thickness```

### Code

Code location: ```/data/joy/BBL/tutorials/code/surfCoupling```

Code descriptions:
* `coupling_v2.R`: a command line R program that estimates coupling for a given list of subjects. Flag options for the coupling job are listed at the top of this script.
* ***** some lines need to be manually changed to point to your scripts dir [specify]
* `kth_neighbors_v3.R`:run by coupling_v2.R and estimates the first k sets of nearest neighbors for each vertex for a particular template.
* `surfCoup_wrapper.sh`: wrapper script for `coupling_v2.R` and `kth_neighbors_v3.R`. It is in this script that the flags for the job are set (i.e. measures, fwhm, etc).
* `grid_submit.sh`: script that calls on `surfCoup_wrapper.sh` to run coupling.

Notes
* **This code requires FS version 5.3** (it will not run on the updated version 6.0). run the following command to set your freesurfer version: `export FREESURFER_HOME=/share/apps/freesurfer/5.3.0`.
* If fwhm is set too low, not enough neighbors can be pulled to calculate coupling (will result in matrices of 0's).

Submit code:
`qsub -q himem.q -V -N nameOfYourJob ./grid_submit.sh`

### Output
Model output folder:
```
```

### Visualize output

How to view the output:
* Load the overlay onto surface of choice (in this case, the pial brain):
```freeview -f /share/apps/freesurfer/6.0.0/subjects/fsaverage5/surf/rh.pial:overlay=**** -viewport 3d```
* There are a number of other surfaces available, including inflated, white, etc.

Screenshots: