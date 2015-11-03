Calling caret in parallel mode is very easy. The training function in caret automatically provides the functionality. The only user task is to register a parallel backend and to make sure to un-register it after training. See also my [R-parallel WIKI](https://github.com/tobigithub/R-parallel/wiki) to see the different parallel backends for R. 

For example the simplified sequential code (not parallel one CPU core):
```R
# train caret regression with one CPU
require(caret); data(BloodBrain); 
fit1 <- train(bbbDescr, logBBB, "knn"); fit1
```

For example to register 4 cores (no worries if you only have 4) and train in parallel
```R
# train caret regression with 4 CPUs
library(doParallel); cl <- makeCluster(4); registerDoParallel(cl) 
  require(caret); data(BloodBrain); 
  fit1 <- train(bbbDescr, logBBB, "knn"); fit1
stopCluster(cl); registerDoSEQ();
```
In both cases we will get the result similar to that, similar because no seed was set, hence the RMSE may change slightly. To explain the above example: **First** register parallel backend, **second** run the caret train function and **third** un-register the parallel backend.

```R
>   fit1 <- train(bbbDescr, logBBB, "knn"); fit1
k-Nearest Neighbors 

208 samples
134 predictors

No pre-processing
Resampling: Bootstrapped (25 reps) 
Summary of sample sizes: 208, 208, 208, 208, 208, 208, ... 
Resampling results across tuning parameters:

  k  RMSE       Rsquared   RMSE SD     Rsquared SD
  5  0.6732761  0.2717121  0.05888422  0.07915765 
  7  0.6565293  0.2857143  0.05542943  0.08616568 
  9  0.6557080  0.2805902  0.04537600  0.07066764 

RMSE was used to select the optimal model using  the smallest value.
The final value used for the model was k = 9. 
```

Final words: Many of the older caret examples use doMC. That is quite frustrating for new beginners who have not worked with R under Windows, because doMC is not supported under WIN. Due to that it is better to use the library(doParallel) which is a new merger of doSNOW and doMC. Or one can also use the native parallel package which is a merger of snow and multicore.

---

