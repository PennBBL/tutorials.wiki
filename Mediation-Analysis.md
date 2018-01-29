Author: Lauren Beard | Date: 29 January 2018 | Replicator: Graham Baum

### Goal
The following tutorial outlines the steps to running a mediation analysis. A mediation model is one that seeks to identify and explain the mechanism or process that underlies an observed relationship between an independent variable and a dependent variable via the inclusion of a third hypothetical variable, known as a mediator variable.

In the case of this tutorial, the IV is SES, the DV is overall accuracy, and the mediator is caudate R2*.

### Published examples
[Family income, parental education and brain structure in children and adolescents](https://www.nature.com/articles/nn.3983/figures/5) 

### Input data
Input for this analysis consists of a singular CSV file containing bblid and the variables to be included in the linear model.

Path to example input data: ```/data/jux/BBL/projects/tutorials/exampleData_jux/mediationAnalysis/mediationExampleData.csv```

### Code

Mediation code: ```/data/joy/BBL/tutorials/code/tutorials/mediationAnalysis/mediationAnalysis.R```

This code can either be run in R using ```source("mediationAnalysis.R")``` or in rstudio from the terminal.

### Output

Note that the following is the primary significant output for analysis. The beta weights (estimates) for variables a, b, and c are produced in the regressions table. The significance of the mediating variable is available in the boot.fit table under a*b p value. 

**These quantitative outputs can be compared to the model attached below for further clarification. 

```
Regressions:
                   Estimate  Std.Err  z-value  P(>|z|)   Std.lv  Std.all
  Y ~                                                                   
    X          (c)    0.083    0.247    0.336    0.737    0.083    0.083
  M ~                                                                   
    X          (a)   -0.427    0.173   -2.468    0.014   -0.427   -0.427
  Y ~                                                                   
    M          (b)   -0.278    0.356   -0.781    0.435   -0.278   -0.278

Defined Parameters:
                   Estimate  Std.Err  z-value  P(>|z|)   Std.lv  Std.all
    ab                0.119    0.152    0.781    0.435    0.119    0.119
    total             0.202    0.224    0.899    0.369    0.202    0.202
```
```
boot.fit
    lhs op     rhs label    est    se      z pvalue ci.lower ci.upper std.lv std.all std.nox
1     Y  ~       X     c  0.083 0.247  0.336  0.737   -0.428    0.565  0.083   0.083   0.085
2     M  ~       X     a -0.427 0.173 -2.468  0.014   -0.799   -0.104 -0.427  -0.427  -0.439
3     Y  ~       M     b -0.278 0.356 -0.781  0.435   -1.022    0.382 -0.278  -0.278  -0.278
4     Y ~~       Y        0.849 0.215  3.957  0.000    0.303    1.127  0.849   0.896   0.896
5     M ~~       M        0.775 0.248  3.127  0.002    0.253    1.216  0.775   0.818   0.818
6     X ~~       X        0.947 0.000     NA     NA    0.947    0.947  0.947   1.000   0.947
7    ab :=     a*b    ab  0.119 0.152  0.781  0.435   -0.185    0.441  0.119   0.119   0.122
8 total := c+(a*b) total  0.202 0.224  0.899  0.369   -0.266    0.651  0.202   0.202   0.207
```

Output model example:

[[https://drive.google.com/file/d/1ycFwAgAo5oCNdRy4u6Jau7MqeLU-QOUz/view?usp=sharing]]


### Additional References
Mediation analysis guide: http://davidakenny.net/cm/mediate.htm