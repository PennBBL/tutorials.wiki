# GAM Syntax and Visualization

Author: Graham Baum | Date: 13 December 2017 | Replicator: Lauren Beard

## Goal:
This tutorial provides an example for how to run a generalized additive model (GAM) on PNC cognitive data using the _mgcv_ package in R. GAMs use penalized splines to estimate both linear and nonlinear patterns of brain development, but avoid over-fitting the data by applying a penalty for increasing levels of nonlinearity, which is estimated from the data using restricted maximum likelihood (REML). Moreover, for group-level statistical analysis, GAMs offer an attractive alternative to general linear models, which only account for linear relationships between age and brain/cognitive phenotypes. 

The code shown below is for cross-sectional data, with no repeated measures. For datasets with repeated measures, see generalized additive mixed effects models, with an overview [here](https://github.com/PennBBL/groupAnalysis/wiki/Generalized-Additive-Mixed-Effects-Models).

## Published Examples:
1. Satterthwaite, Theodore D., et al. "Impact of puberty on the evolution of cerebral perfusion during adolescence." _Proceedings of the National Academy of Sciences_ 111.23 (2014): 8643-8648.
2. Baum, Graham L., et al. "Modular Segregation of Structural Brain Networks Supports the Development of Executive Function in Youth." _Current Biology_ 27.11 (2017): 1561-1572.e8.

## Input Data:
The input dataset comes from Graham's _Current Biology_ paper, includes demographics, structural brain network measures, and cognitive performance measures. When running a GAM, it is imperative to make sure variables are assigned appropriate classes. In order to fit an interaction term in the model (e.g., Age x Sex), you must set Sex as an **ordered factor**.

The input data can be found here: `/data/joy/BBL/tutorials/exampleData/gam/Baum_currBiol_n882_cog_structNet_20171212.csv`

## Code:
Code can be found here: `/data/joy/BBL/tutorials/code/gam/GAM_tutorial.R`

## Syntax:

### Examine data for presence of non-linearity


### Fit a GAM to estimate linear/nonlinear Age effects on Executive Efficiency
`ExecEff_Age_gam <- gam(F3_Executive_Efficiency ~ s(age_in_yrs, k=4) + Sex, method="REML", data = n880_cog_df)`

We specify the non-linear term using the spline, or s(), function.

### Look at results
`summary(ExecEff_Age_gam)`

### Extract p-value of s(age) term
`summary(ExecEff_Age_gam)$s.table[1,4]`

Here, the _k_ term defines the number of knots for fitting penalized splines. Higher _k_ values will result in more flexible (nonlinear) fits. If you want the _mgcv_ to define the number knots in a data-driven fashion, using Generalized Cross Validation (GCV) instead of REML, set `k=-1`

### Model an Age by Sex interaction
`ExecEff_AgeSex_gam <- gam(F3_Executive_Efficiency ~ s(age_in_yrs, by=Sex, k=4) + Sex, method="REML", data = n880_cog_df)`

Note again that Sex must be an **_ordered_** factor to estimate an interaction term within a GAM.

### Basic visualization of nonlinear Age effect using visreg
`visreg(ExecEff_Age_gam, 'age_in_yrs', xlab="Age(years)", ylab="Executive Efficiency (z-score)")`

The next part of the code uses _visreg_ and _ggplot2_ to visualize the nonlinear fits estimated by the GAM. This offers a more granular approach compared to using the basic options provided by _visreg_.

## Output: Visualizing GAM Fit
![](https://github.com/PennBBL/tutorials/blob/88afbec228d711d6c8e819b8c6e45be6828188d5/code/gam/gam_tutorial_output.png)
