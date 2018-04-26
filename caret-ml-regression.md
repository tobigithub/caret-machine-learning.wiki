 
In **regression analysis** a dependent variable (y) is determined by a number of independent predictor variables (x1,x2,x3) which are associated by a linear or non-linear function. There are a number of performance measures to evaluate linear and non-linear regressions. The most common ones are [R^2](https://en.wikipedia.org/wiki/Goodness_of_fit) (squared correlation coefficient) and RMSE (root mean square error). The higher R^2 the better (1 = best) and the lower the RMSE (0 = best) the better. Because some models are slow and use lots of memory they can/shall be excluded. It is also recommended to perform a visualization of observed vs predicted values and to perform a residual analysis to detect outliers or other abnormalities.

---

**Apply all caret models to a regression problem**

Most people who use caret for the first time want to apply multiple models to figure out which model performs the best. The example below applies all working (Nov 2015) models to the small cars dataset and compares R^2 and RMSE. The results are then conveniently exported to the active web browser using library(DT). The data table can be sorted according to performance measures (r2 and rmse) and exported to spreadsheet software.

![caret-compare-all-regression-models](https://cloud.githubusercontent.com/assets/2569565/11019134/21f38af4-859f-11e5-8bbc-497eccfdd1ad.PNG)

```R
# load caret and DT the cars data set
require(caret); require(DT);  data(cars);

# get all model names just as example (we only use fast ones)
m <- unique(modelLookup()[modelLookup()$forReg,c(1)])

# fill variable m with the working models  
m <- c("avNNet", "bagEarth", "bagEarthGCV", 
"bayesglm", "bdk", "blackboost", "Boruta", "brnn", "BstLm" , 
"bstTree", "cforest", "ctree", "ctree2", "cubist", "DENFIS", 
"dnn", "earth", "elm", "enet", "enpls", "evtree", 
"extraTrees",  "gamLoess",  "gaussprLinear", "gaussprPoly", "gaussprRadial", 
"gcvEarth","glm", "glmboost", "glmnet", "icr", "kernelpls", 
"kknn", "knn",  "krlsRadial", "lars" , "lasso", 
"leapBackward", "leapForward", "leapSeq", "lm", "M5", "M5Rules", 
"mlpWeightDecay", "neuralnet" , "partDSA", 
"pcaNNet", "pcr", "penalized", "pls", "plsRglm", "ppr", 
"qrf" , "ranger",  "rf", "rfRules", "rbfDDA",
"ridge", "rknn", "rknnBel", "rlm", "rpart", "rpart2", "rqlasso", 
"rqnc", "RRF", "RRFglobal",  "rvmPoly", "rvmRadial", 
"SBC", "simpls", "spls", "superpc" , 
"svmLinear", "svmLinear2", "svmPoly", "svmRadial", "svmRadialCost", 
"treebag", "widekernelpls", "WM", "xgbLinear", 
"xgbTree", "xyf")
 
 
# load all packages (does not really work due to other dependencies)
suppressPackageStartupMessages(ll <-lapply(m, require, character.only = TRUE))

# define x and y for regression
y <- mtcars$mpg; x <- mtcars[, -mtcars$mpg];

# load all libraries
library(doParallel); cl <- makeCluster(detectCores()); registerDoParallel(cl)

# use lapply/loop to run everything
t2 <- lapply(m,function(i) 
	{cat("----------------------------------------------------","\n");
	set.seed(123); cat(i," <- loaded\n");
	t2 <- train(y=y, x=x, (i), trControl = trainControl(method = "boot632"))
	}
)

# use lapply to print the results
r2 <- lapply(1:length(t2), function(i) 
		{cat(sprintf("%-20s",(m[i])));
		cat(round(t2[[i]]$results$Rsquared[which.min(t2[[i]]$results$RMSE)],4),"\t");
		cat(round(t2[[i]]$results$RMSE[which.min(t2[[i]]$results$RMSE)],4),"\t")
		cat(t2[[i]]$times$everything[3],"\n")
		}
)

# stop the parallel processing and register sequential front-end
stopCluster(cl); registerDoSEQ();

# preallocate data types
i = 1; MAX = length(t2);
x1 <- character() # Name
x2 <- numeric()   # R2
x3 <- numeric()   # RMSE
x4 <- numeric()   # time [s]
x5 <- character() # long model name
 
# fill data and check indexes and NA
for (i in 1:length(t2)) {
    x1[i] <- t2[[i]]$method
    x2[i] <- as.numeric(t2[[i]]$results$Rsquared[which.min(t2[[i]]$results$RMSE)])
    x3[i] <- as.numeric(t2[[i]]$results$RMSE[which.min(t2[[i]]$results$RMSE)])
    x4[i] <- as.numeric(t2[[i]]$times$everything[3])
    x5[i] <- t2[[i]]$modelInfo$label
}
  
# coerce to data frame
df1 <- data.frame(x1,x2,x3,x4,x5, stringsAsFactors=FALSE)

# print all results to R-GUI
df1

# call web browser output with sortable column names
datatable(df1,  options = list(
		columnDefs = list(list(className = 'dt-left', targets = c(0,1,2,3,4,5))),
		pageLength = MAX,
  		order = list(list(2, 'desc'))),
		colnames = c('Num', 'Name', 'R^2', 'RMSE', 'time [s]', 'Model name'),
	        caption = paste('Regression results from caret models',Sys.time()),
	        class = 'cell-border stripe')  %>% 	       
	        formatRound('x2', 3) %>%  
	        formatRound('x3', 3) %>%
	        formatRound('x4', 3) %>%
		    formatStyle(2,
		    background = styleColorBar(x2, 'steelblue'),
		    backgroundSize = '100% 90%',
		    backgroundRepeat = 'no-repeat',
		    backgroundPosition = 'center'
)
```

---

**Plot observed vs predicted values in regression**

This is an example from the caret manual which compares two models and plots observed-vs-predicted values for each of them. First a CART model is trained and then a PLS model. Both of the models are compared and predicted vs observed results are printed for the test and training set using the caret function
 
![caret-plotobsvspred](https://cloud.githubusercontent.com/assets/2569565/11019132/066f287e-859f-11e5-9a36-bf46f50ce892.PNG)

```R
require(caret)
require(mlbench)
data(BostonHousing)
 

# train tree model
set.seed(12345)
rpartFit <- train(BostonHousing[1:100, -c(4, 14)], 
                  BostonHousing$medv[1:100], 
                  "rpart", tuneLength = 9)
# train PLS model
set.seed(12345)
plsFit <- train(BostonHousing[1:100, -c(4, 14)], 
                BostonHousing$medv[1:100], 
                "pls")

# train cubist model    
set.seed(12345)
cubistFit <- train(BostonHousing[1:100, -c(4, 14)], 
                BostonHousing$medv[1:100], 
                "cubist")               

# predict test set 
predVals <- extractPrediction(list(rpartFit, plsFit, cubistFit), 
                              testX = BostonHousing[101:200, -c(4, 14)], 
                              testY = BostonHousing$medv[101:200], 
                              unkX = BostonHousing[201:300, -c(4, 14)])
# plot graph to compare models
plotObsVsPred(predVals)

# get RMSE and R2
getTrainPerf(rpartFit)
getTrainPerf(plsFit)
getTrainPerf(cubistFit)

# summary(rpartFit)
# summary(plsFit)
# summary(cubistFit)
````
 

----

**Links**

**Source Code**
[caret-regression](https://github.com/tobigithub/caret-machine-learning/tree/master/caret-regression) - Source code example for caret regression analysis
