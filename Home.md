# Linear Mixed Effects Regression

The `lme4` package is used for this. LMER combines both fixed effects and random effects in terms of a linear predictor (independent) variable expression from which the conditional mean of the response can be evaluated. 

In R, this what a simple linear model looks like: `y ~ x + ε`, in which `y` is the outcome variable and `x` is the predictor variable. In other words, modeling `y` as a function of `x`. The `ε` represents error, or deviations from our predictions due to “random” factors that we cannot control experimentally. Here, `x` is a fixed effect. 

If we were to add a second fixed effect (predictor variable), our formula would look like this: `y ~ x1 + x2 + ε`.

A problem with this simple linear regression occurs if participants give multiple responses for a predictor variable, because it violates the independence assumption: Multiple responses from the same subject cannot be regarded as independent from each other. So, you can deal with this by adding a random effect for subject. This allows us to resolve this non-independence by assuming a different “baseline” pitch value for each subject. We can model these individual differences by assuming different random intercepts for each subject. That is, each subject is assigned a different intercept value, and the mixed model estimates these intercepts for you. Thus, the general error term "ε" now has structured variation of sorts. 

The mixture of fixed and random effects is what makes the mixed model a mixed model. Our updated R formula looks like this: `y ~ x1 + x2 + (1|subject) + ε`. What the `(1|subject)` is saying is “assume an intercept that’s different for each
subject”, with the "1" standing for the intercept here. You can think of this formula as telling your model that it should expect that there’s going to be multiple responses per subject, and these responses will depend on each subject’s baseline level.

## The "lme4" Package

In R, `lmer()` is the command for fitting linear mixed-effects models. The `lme4` package provides functions for fitting and analyzing mixed models: linear (`lm`), generalized linear (`glmer`), and nonlinear (`nlmer`). 

### Mixed Models in R

First, install or load the `lme4` package.

```
install.packages("lme4")

library(lme4)
```

Next, you need to account for missing values in your data. A few N/A values in your dataset won't ruin your mixed model analyses, but too many might.

```
# for necessary variables, check for missing values
which(is.na(dataset$variable.name))
```

Now we're gonna create our mixed model using the `lmer` command. We create a separate R object for each model using an assignment operator. If we were to just input `lmer(DV ~ IV, data=df.name)`, we'd get an error message because our model needs a random effect and we only specified a single fixed effect. You can add random effects for subjects (i.e., participants) and for items (i.e., stimuli or scenarios). 

```
new.lmer.model <- lmer(y ~ x + (1|subject) + (1|stimuli), data=df.name)
```

You've now saved the new linear mixed-effects model in R. You can get a summary of this model:


```
summary(new.lmer.model)
```

In the `summary()` command output, focus primarily on the "Random Effects" and "Fixed Effects" portions. For the Random Effects, the "Std. Dev." column tells you how much variability in the dependent variable there is due to subject and stimuli (our two random effects). The "Residual" stands for the variability that's not due to subject and stimuli; this is our "ε", the “random” deviations from the predicted values that are not due to subjects and items. In the Fixed Effects output, the coefficient (the variable right below "(Intercept)") represents the slope for the phenomena-of-interest's effect. 

If you wanted to add an additional fixed effect:

```
new.lmer.model <- lmer(y ~ x1 + x2 + (1|subject) + (1|stimuli), data=df.name)
```

To compare two different LMER models–one with the effect and one without the effect–run an ANOVA. So, you have one null model and one full model. 

```
lmer.null <- lmer(y ~ x1 + (1|subject) + (1|stimuli), data=df.name)
lmer.full <- lmer(y ~ x1 + x2 + (1|subject) + (1|stimuli), data=df.name)

anova(lmer.null, lmer.full)
```

## Useful Links:

* [R companion for lmerTest tutorial](http://www2.compute.dtu.dk/courses/02930/SummerschoolMaterialWeb/Readingmaterial/MixedModels-TuesdayandFriday/Packageandtutorialmaterial/lmerTestTutorial.pdf)
* [Very basic tutorial for performing LMER](https://docs.google.com/viewer?url=http%3A%2F%2Fwww.bodowinter.com%2Ftutorial%2Fbw_LME_tutorial2.pdf&embedded=true&chrome=false&dov=1)

***
# Bootstrapping

Bootstrapping is a statistical technique that falls under the broader heading of resampling. This technique involves a relatively simple procedure but repeated so many times that it is heavily dependent upon computer calculations. Bootstrapping provides a method other than confidence intervals to estimate a population parameter.

## The "bootES" Package ("Bootstrap Effect Sizes")

This package finds bootstrap confidence intervals for unstandardized and standardized effect-size measures appropriate for experimental and survey research. These include effect sizes for mean effects, mean differences, contrasts, correlations, and differences between correlations.

When your data frame is a single column of numbers, and no grouping variable is provided, `bootES` finds the mean of that column and its bootstrap confidence interval.  The standardized effect-size options are: "r", which expresses the effect as Pearson's r; "cohens.d" or "hedges.g", both of which express an effect in standard deviation units, where the standard deviation is computed as the sample estimate of the population standard deviation, e.g., sqrt(SS/(n-1)); "cohens.d.sigma", which expresses an effect in standard deviation units, where the standard deviation of the sample is taken as the population standard deviation, e.g., sqrt(SS/n); and "akp.robust.d", which expresses an effect in standard deviation units, where the mean of the sample is computed as the trimmed sample estimate of the mean and the standard deviation is computed as the scaled and winsorized standard deviation of the sample.