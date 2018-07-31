# GAM Syntax and Visualization

Author: Graham Baum | Date: 13 December 2017 | Replicator: Lauren Beard | Additions: Ursula Tooley | Date: August 1 2018

## Goal:
This tutorial provides an example for how to run a generalized additive model (GAM) on PNC cognitive data using the _mgcv_ package in R. GAMs use penalized splines to estimate both linear and nonlinear patterns of brain development, but avoid over-fitting the data by applying a penalty for increasing levels of nonlinearity, which is estimated from the data using restricted maximum likelihood (REML). Moreover, for group-level statistical analysis, GAMs offer an attractive alternative to general linear models, which only account for linear relationships between age and brain/cognitive phenotypes. 

The code shown below is for cross-sectional data, with no repeated measures. For datasets with repeated measures, see generalized additive mixed effects models, with an overview [here](https://github.com/PennBBL/groupAnalysis/wiki/Generalized-Additive-Mixed-Effects-Models).

## Published Examples:
1. Satterthwaite, Theodore D., et al. "Impact of puberty on the evolution of cerebral perfusion during adolescence." _Proceedings of the National Academy of Sciences_ 111.23 (2014): 8643-8648.
2. Baum, Graham L., et al. "Modular Segregation of Structural Brain Networks Supports the Development of Executive Function in Youth." _Current Biology_ 27.11 (2017): 1561-1572.e8.

## Input Data:
The input dataset comes from Graham's _Current Biology_ paper, includes demographics, structural brain network measures, and cognitive performance measures. When running a GAM, it is imperative to make sure variables are assigned appropriate classes. In order to fit an interaction term in the model (e.g., Age x Sex), you must set Sex as an **ordered factor**. 

This method of fitting an interaction in a GAM only supports two groups in your factor. In the case that your factor has more than two groups, you will need to rely on a different model. For non-linear by linear continuous interactions, see guidance [here](https://github.com/PennBBL/groupAnalysis/wiki/Model-Comparison-Using-Parametric-Bootstrap) 

The input data can be found here: `/data/joy/BBL/tutorials/exampleData/gam/Baum_currBiol_n882_cog_structNet_20171212.csv`

## Code:
Code can be found here: `/data/joy/BBL/tutorials/code/gam/GAM_tutorial.R`

## Syntax:

### Examine data for presence of non-linearity
`model<-gamm(F3_Executive_Efficiency~s(age_in_yrs)+Sex, data=n880_cog_df)`

We test for non-linearity in the data using the restricted likelihood ration test, implemented in the _exactRLRT()_ function from the _RLRsim_ package. This function provides a restricted likelihood ratio test using simulated values from the finite sample distribution to test for testing whether the variance of the random effect is zero. In terms of generalized additive models, we need to either use _gamm4()_ or _gamm()_ from the mgcv package in order to test for non-linearity using the restricted likelihood ratio test.

`exactRLRT(model$lme, nsim=10000)`

For cross-sectional data, we can use _exactRLRT()_. In this case, the null will be that the variance of the random effect is equal to zero (or linearity of the model). 

The mechanism behind _gamm()_ is to fit the linear regressor as a fixed effect using a linear mixed effects model and the non-linear term will be fitted using the random effects, so if the variance of the random effects equal zero then there's no non-linearity in the fit. If _exactRLRT()_ estimates a very low p-value, as it does here, we reject the null hypothesis in favor of the non-linearity of the model and proceed onwards with using GAMs to model non-linear effects.

### Fit a GAM to estimate linear/nonlinear Age effects on Executive Efficiency
`ExecEff_Age_gam <- gam(F3_Executive_Efficiency ~ s(age_in_yrs, k=4) + Sex, method="REML", data = n880_cog_df)`

We specify the non-linear term using the spline, or s(), function. We can fit fixed or penalized splines using the fx argument in the s() function (``fx=TRUE`` fits a fixed spline). The mechanism behind gam is to calculate different splines of your data and fit them at the same time to find which coefficients are significant, so the final product is the sum of several terms of the same variable (i.e. having x1 + (x1)^2 + (x1)^3 in a linear regression).

Penalized splines are the default here and tend to be more useful since they allow you to find the optimal number of needed terms in order to find the best overall fit for the data, giving you an overall spline with less degrees of freedom. Fixed splines will fit all the different terms generated and will be costly when it comes to the number of degrees of freedom from the smooth terms.

### Look at results
`summary(ExecEff_Age_gam)`

### Extract p-value of s(age) term
`summary(ExecEff_Age_gam)$s.table[1,4]`

Here, the _k_ term defines the number of knots for fitting penalized splines. Higher _k_ values will result in more flexible (nonlinear) fits. If you want the _mgcv_ to define the number knots in a data-driven fashion, using Generalized Cross Validation (GCV) instead of REML, set `k=-1`

### Model an Age by Sex interaction
`ExecEff_AgeSex_gam <- gam(F3_Executive_Efficiency ~ s(age_in_yrs, k=4) + s(age_in_yrs, by=Sex, k=4) + Sex, method="REML", data = n880_cog_df)`

Note again that Sex must be an **_ordered_** factor to estimate an interaction term within a GAM. 

### Test significance of the interaction
`summary(ExecEff_AgeSex_gam)$s.table`

If you pass the group as an **_ordered_** factor with two groups, then you can interpret the p-values from the _summary()_ gam output for the interaction term, which is testing the difference in smooths between the reference level of your ordered factor and the other group of your factor variable. This yields similar results as if you compared two nested models (larger model including the interaction and smaller model without) using _anova.gam()_.

### Basic visualization of nonlinear Age effect using visreg
`visreg(ExecEff_Age_gam, 'age_in_yrs', xlab="Age(years)", ylab="Executive Efficiency (z-score)")`

The next part of the code uses _visreg_ and _ggplot2_ to visualize the nonlinear fits estimated by the GAM. This offers a more granular approach compared to using the basic options provided by _visreg_.

## Output: Visualizing GAM Fit
![](https://github.com/PennBBL/tutorials/blob/88afbec228d711d6c8e819b8c6e45be6828188d5/code/gam/gam_tutorial_output.png)

## Additional References

[A thorough (if somewhat technical) guide to GAMs using _mgcv_](https://m-clark.github.io/generalized-additive-models/preface.html)

[Some guidance from Dr. Joseph Roy's course on interactions, random effects, and different splines](https://jroy042.github.io/nonlinear/week3.html)

[Gavin Simpson's blog post on comparing smooths in categorical-smooth interactions](https://www.fromthebottomoftheheap.net/2017/12/14/difference-splines-ii/)