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

This code can simply be run using R.

### Output
```
> summary(fit_sem, fit.measures=TRUE, standardize=TRUE, rsquare=TRUE)

  Number of observations                            19

  Estimator                                         ML
  Minimum Function Test Statistic                0.000
  Degrees of freedom                                 0

Model test baseline model:

  Minimum Function Test Statistic                5.908
  Degrees of freedom                                 3
  P-value                                        0.116

User model versus baseline model:

  Comparative Fit Index (CFI)                    1.000
  Tucker-Lewis Index (TLI)                       1.000

Loglikelihood and Information Criteria:

  Loglikelihood user model (H0)                -76.385
  Loglikelihood unrestricted model (H1)        -76.385

  Number of free parameters                          5
  Akaike (AIC)                                 162.770
  Bayesian (BIC)                               167.492
  Sample-size adjusted Bayesian (BIC)          152.102

Root Mean Square Error of Approximation:

  RMSEA                                          0.000
  90 Percent Confidence Interval          0.000  0.000
  P-value RMSEA <= 0.05                             NA

Standardized Root Mean Square Residual:

  SRMR                                           0.000

Parameter Estimates:

  Information                                 Observed
  Standard Errors                            Bootstrap
  Number of requested bootstrap draws            10000
  Number of successful bootstrap draws           10000

Regressions:
                   Estimate  Std.Err  z-value  P(>|z|)   Std.lv  Std.all
  Y ~                                                                   
    X          (c)    0.083    0.247    0.336    0.737    0.083    0.083
  M ~                                                                   
    X          (a)   -0.427    0.173   -2.468    0.014   -0.427   -0.427
  Y ~                                                                   
    M          (b)   -0.278    0.356   -0.781    0.435   -0.278   -0.278

Variances:
                   Estimate  Std.Err  z-value  P(>|z|)   Std.lv  Std.all
   .Y                 0.849    0.215    3.957    0.000    0.849    0.896
   .M                 0.775    0.248    3.127    0.002    0.775    0.818

R-Square:
                   Estimate
    Y                 0.104
    M                 0.182

Defined Parameters:
                   Estimate  Std.Err  z-value  P(>|z|)   Std.lv  Std.all
    ab                0.119    0.152    0.781    0.435    0.119    0.119
    total             0.202    0.224    0.899    0.369    0.202    0.202
```

Screenshot example:

#####


### Additional References
Mediation analysis guide: http://davidakenny.net/cm/mediate.htm