Author: Lauren Beard | Date: 29 January 2018 | Replicator: Graham Baum

### Goal
The following tutorial outlines the steps to running a mediation analysis. A mediation model is one that seeks to identify and explain the mechanism or process that underlies an observed relationship between an independent variable and a dependent variable via the inclusion of a third hypothetical variable, known as a mediator variable.

In the case of this tutorial, the IV is SES, the DV is overall accuracy, and the mediator is caudate R2*.

### Published examples
[Family income, parental education and brain structure in children and adolescents](https://www.nature.com/articles/nn.3983/figures/5) 

### Input data
Input for this analysis consists of a singular CSV file containing bblid and the variables to be included in the linear model.

Path to example input data: ```/data/jux/BBL/projects/tutorials/exampleData_jux/mediationAnalysis/n13_fsGLM_demos.csv```

### Code

Code location: ```/data/joy/BBL/tutorials/code/tutorials/mediationAnalysis```
* Code to run analysis: ```mediationAnalysis.R```

### Command Syntax 

1. Create the concatenated input subject data and design files: ./```fsGLM_tutorial.sh```
2. Create screenshots: ```/data/joy/BBL/tutorials/code/tutorials/fsGLM/fsGLM_screenshots.sh``` ```/path/to/model/output``` lowerthresh,upperthresh contrast#


### Output
Model output folder:
```

```

Screenshot example:

#####


### Additional References
Mediation analysis guide: http://davidakenny.net/cm/mediate.htm