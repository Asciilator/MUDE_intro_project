# Report

## Part 1

For part 1, Try splitting into pairs within your group and each choose a model to consider, then after a few minutes regroup and explain your results to each other. Please refer to the book if you are unsure about any terms.

The question below refers to the 4 examples in Part 1 of the notebook.

**1.1 Classify the models in the examples using the categories in the textbook. Please provide an explanation of your choice.**

Model 1: Mechanistic or data-driven. The model uses direct temperature measurements to determine the heat exchange, precipitation, river discharge and ice melting rate, by assuming that these quantities are not determined beforehand (which would be the case in a phenomenological model). Thus, a thermodynamic/physical law has to be used to determine these quantities solely based on temperature data. It could also be data-driven if only historical temperature data is used to derive the relation between temperate and heat exchange without using physical laws.
Model 2: Phenomenological model. This model is specified to be on a regional scale. Moreover, the heat of the sun, cloud coverage and snow/ice cover are provided as observations, which are used to determine the heat absorption and rate of ice melting. Therefore, it necessary to infer how these quantities are related to each other, which is done in a phenomenological model. 
Model 3: Mechanistic model. this is physics-based model that translates measurable boundary conditions (discharge, temperature) into system behavior, unlike phenomenological models that rely on correlations instead of physical laws. And this is not data-driven since the relationship between the quantities are not learned from data.
Model 4: Since the velocity is derived from past measurement that are represented with a probability distribution, this is based on data-driven inference, so this is a data-driven model. The model also calculates the tension based on stochastic velocity, which is based on physical laws, which could also make this model a mechanistic one.

**1.2 Place each model on the tradeoff triangle (shown below) and provide an explanation of your choice.**

![triangle](Driehoek.png)

**1.3 What simplifications are made in the models?**

1. dynamic, non-linear, time-variant, deterministic 
2. static,  non-linear, time-variant,   deterministic
3. dynamic,  linear,     time-invariant, deterministic 
4. dynamic, linear, time-invariant,   stochastic

**1.4 What types of uncertainty are the models affected by?**

Model 1: All types of uncertainty are present. It includes aleatoric uncertainty since climate systems are inherently extremely variable (ENSO phases, random weather fluctuations).Even with a perfect model, outcomes may vary every period. Also epistemic because the measurements are approximations which have limited spatial resolution and are limited by incomplete knowledge of the processes. Also error, since numerical, approximations errors may occur and biases in relating the atmosphere with the ocean.
Model 2: Aleatoric since heat of the sun, cloud coverage and snowfall have inherently random. Also epsitemic since the heat absorption and rate of ice melting are determined solely based on heat of sun, cloud coverage and snow/ice cover, while other factors may also play a role. Also error in measuring solar radiation, cloud coverage may take place.
Model 3: Errors in determening discharge, water temperate and stress and strain are present. Epistemic also because other factors may play a role in predicting the deformation and movement of ice like ice geometry and riverbed conditions. Also aleatoric since fluctuations in discharge and micro-scale ice cracking are unpredictable.
Model 4: Errors in measurements of historical velocity data, error in statistical fitting with probability distributions. Also aleatoric since ice drift velocities vary year to year due to randomness, which is why probability distributions are used in the first place. Since only historical data is relevant and no physical process is trying to be resolved, lack of knowloedge is not a limiting factor. So no epistemic uncertainty.

## Part 2

Before answering these questions, please work through Part 2 of the notebook.

**2.1 For model 1, what does the coefficient of determination $R^2$ tell you?. What can you conclude from this?**
The coefficient of determination $R^2$ measures how well the regression line explains the variability of the observed data.

$R^2 = 1$ means a perfect fit (all data points lie on the regression line).

$R^2 = 0$ means the regression line does not explain any of the variability (it is no better than the mean).

$R^2$ tells us how much of the year-to-year variation in breakup dates can be explained by a linear trend over time.

If $R^2$ is relatively low, it means that while there might be a slight long-term trend (e.g., earlier breakups over time due to warming), a large part of the variability is caused by short-term fluctuations (weather, river conditions) not captured by the linear model.

$R²$ is 16,4%, which means that the model is not accurate and probably insufficient to predict reality accurately. 


**2.2 For model 1, describe the resulting two plots. What can you conclude from this?**

The first plot shows the actual data (in blue) and the model prediction (in red). This highlights the difference between these two. You see a clear downward red trend line: on average the break-up happens earlier over time (negative slope). The blue points are widely scattered around that line (≈ ±10–15 days), showing large year-to-year variability that a simple linear trend can’t explain. The linear line captures the variability very poorly. 

The second plot shows the relation between the actual data (x-axis) and predicted data (y-axis), which makes the difference between the two even clearer. An accurate prediction would plot the points on the 45-degree line.

In the next plot with the 95% confidence intervals, the dashed bands show the range in which an individual year’s breakup is expected to fall ~95% of the time if the linear-model assumptions hold (independent, Gaussian, constant-variance residuals). Most points lie inside the bands, but more than the ideal 5% appear outside. That suggests the simple linear model doesn’t capture all structure (e.g., weather variability, other drivers), or that residuals aren’t perfectly Gaussian/constant-variance.

**2.3 For model 1, what can you conclude from looking at the error bars? Would you have confidence in this model?**

Looking at the error bars, it can be concluded that there is a large uncertainty in the model. The error bars cover a wide range of days, about 23, where the ice will probably break. This is not a model we would have confidence in, because the range is so wide

**2.4 For model 2, please describe the resulting two plots. What can you conclude from this? Looking at the error bars, would you have confidence in this model?**

The two plots are not very different from the plots of model 1. The only difference is a slightly curved fit and slightly better results. 


**2.5 Which model, if any, do you think is better according to Goodness of Fit metrics? Why?**

Both models do a poor job of predicting the day on which the ice breaks. The calculated factor for the 95% confidence interval range (k) for both models are respectively 11,56 days and 11,48 days, which is a very broad range (given that predictions are to be made to the minute). Also, for both models the second plot does not represent the diagonal line very well. It is clear that there is somewhat of a correlation between the year and the number of days, but a linear or quadratic model cannot capture all the variability in the data.

## Part 3

**3.1 (Optional but recommended) Based on these models and the data you have available, make a prediction for the ice breakup for next year!**

The model predicted (see python script in analysis notebook file) that it is 118 days.

**3.2 (Optional but recommended) Outline your own conceptual model based on what you have learned in the notebook. Explain your choices.**
1) Purpose & scope

Predict next year’s break-up day-of-year (DOY) for the Tanana River at Nenana using only historical DOY vs Year. No weather/discharge/teleconnections are used; those drivers are represented implicitly as stochastic variability.

2) System boundary & components

Long-term driver (climate signal): a smooth function of time that shifts the mean break-up date (earlier over decades).

Interannual driver (weather/river variability): short-term fluctuations around that mean.

Observation process: small measurement error in the recorded DOY.

> Jialei Ding and Robert Lanzafame, Delft University of Technology. CC BY 4.0, more info [on the Credits page of Workbook](https://mude.citg.tudelft.nl/workbook-2025/credits.html).
