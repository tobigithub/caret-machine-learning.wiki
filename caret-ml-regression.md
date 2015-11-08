 
**Regressions**. Most people who use caret want to apply multiple models to figure out which model performs the best. There are a number of performance measures to evaluate linear and non-linear regressions. The most common ones are [R^2](https://en.wikipedia.org/wiki/Goodness_of_fit) (squared correlation coefficient) and RMSE (root mean square error). The higher R^2 the better (1 = best) and the lower the RMSE (0 = best) the better. Because some models are slow and use lots of memory they can/shall be excluded. It is also recommended to perform a visualization of observed vs predicted values and to perform a residual analysis to detect outliers or other abnormalities.

**Apply all caret models to a regression problem**

```R

```

**Plot observed vs predicted values in regression**

This is an example from the caret manual which compares two models and plots observed-vs-predicted values for each of them. First a CART model is trained and then a PLS model. Both of the models are compared and predicted vs observed results are printed for the test and training set using the caret function
 
![caret-plotobsvspred](https://cloud.githubusercontent.com/assets/2569565/11019132/066f287e-859f-11e5-9a36-bf46f50ce892.PNG)

```R
require(caret)
require(mlbench)
data(BostonHousing)
 
set.seed(123)
rpartFit <- train(BostonHousing[1:100, -c(4, 14)], 
                  BostonHousing$medv[1:100], 
                  "rpart", tuneLength = 9)
set.seed(123)
plsFit <- train(BostonHousing[1:100, -c(4, 14)], 
                BostonHousing$medv[1:100], 
                "pls")
 
predVals <- extractPrediction(list(rpartFit, plsFit), 
                              testX = BostonHousing[101:200, -c(4, 14)], 
                              testY = BostonHousing$medv[101:200], 
                              unkX = BostonHousing[201:300, -c(4, 14)])
 
plotObsVsPred(predVals)

````
 

----

**Links**

**Source Code**