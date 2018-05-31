Author: Lauren Beard | Date: 31 May 2018 | Replicator: Graham Baum

### Goal
Conduct surface-based, locally-weighted regression using Simon Vandekar's method.

### Example References
Paper: Vandekar, S. N., Shinohara, R. T., Raznahan, A., Hopson, R. D., Roalf, D. R., Ruparel, K., … Satterthwaite, T. D. (2016). Subject-level Measurement of Local Cortical Coupling. NeuroImage, 133, 88–97. http://doi.org/10.1016/j.neuroimage.2016.03.002

Source code: [https://bitbucket.org/simonvandekar/coupling](https://bitbucket.org/simonvandekar/coupling)

### Input data

Input for this analysis consists of a csv that lists bblid/scanid. It also requires that the subjects have been processed using freesurfer.

Input data: ```/data/joy/BBL/tutorials/exampleData/surfCoupling/exData_surfCoup.csv```

### Code

Code location: ```/data/joy/BBL/tutorials/code/surfCoupling```

Important note: this code requires FS version 5.3 (it will not run on the updated version 6.0). Run the following command to set your freesurfer version: `export FREESURFER_HOME=/share/apps/freesurfer/5.3.0`.

Submit code:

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