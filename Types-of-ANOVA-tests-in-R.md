## `anova()` vs `aov()` vs `Anova()`  

* The `anova()` and `aov()` functions from the `R` package `stats` are Type I Sums of Squares (also known as sequential or incremental SS) tests, which means that these functions consider each variable in the model sequentially.  

  * For example, in `y ~ age + sex + group`, first the model fits age, then it fits sex controlling for age, then it fits group controlling for age and sex.  

  * If you put group first in the model: `y ~ group + age + sex`, you are not controlling for age and sex in the estimates of group.  

* In contrast, Types II and III SS (also known as partial SS) are tests where each effect is adjusted for other effects (which is typically what we are interested in). 

  * To get a Type II SS test from `anova()` in our example above, you would have to make sure group is the last variable in the model to account for this sequential input: `y ~ age + sex + group`   

  * Alternatively, you could run `Anova()` from the `R` package `car`, which computes Type II SS tests.  

    * In the case of a model with main effects only, the results from `anova()` with the variable of interest last in the model and the results from `Anova()` (where order doesn't matter) will be the same.

* A good rule of thumb if you are unsure about whether your function is computing a Type I, II, or III SS test is to keep your variable of interest last in the model after your covariates.

* However, keep in mind this becomes more complex for models with interactions. For the differences between Type I, Type II, and Type III SS if you have interactions in your model, see http://md.psych.bio.uni-goettingen.de/mv/unit/lm_cat/lm_cat_unbal_ss_explained.html

* Note: This is specific to ANOVAs. The order of variables does not matter in regression such as lm() and gam() as these methods analyze all predictors in parallel, correcting for all predictors at once. The only exception is if you compute stepwise regression.