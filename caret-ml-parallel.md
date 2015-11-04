Calling caret in parallel mode is extremely easy. The training function in caret automatically provides the functionality. The only user task is to register a parallel backend and to make sure to un-register it after training. See also my [R-parallel WIKI](https://github.com/tobigithub/R-parallel/wiki) to see the different parallel backends for R. Once the sequential code is validated and running all calculations should be carried out in parallel. To make sure its using all CPU power use Ctr-Alt-Del under Windows or "Activity Monitor" in Mac Spotlight or "System monitor" under LINUX.

**Sequential code** (one CPU core):
```R
# train caret regression with one CPU
require(caret); data(BloodBrain); 
fit1 <- train(bbbDescr, logBBB, "knn"); fit1
```

**Parallel code** register 4 cores (no worries if you only have 4) and train in parallel
```R
# train caret regression with 4 CPUs
library(doParallel); cl <- makeCluster(4); registerDoParallel(cl) 
  require(caret); data(BloodBrain); 
  fit1 <- train(bbbDescr, logBBB, "knn"); fit1
stopCluster(cl); registerDoSEQ();
```
In both cases we will get the same result if a seed was set. To explain the above example: **First** register parallel backend, **second** run the caret train function and **third** un-register the parallel backend. There is of course a certain [overhead] (https://github.com/tobigithub/R-parallel/wiki/R-parallel-Snippets) for setting-up parallel functions its usually a few seconds.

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
The advantage of parallel code is extreme, in many cases the scaling is linear, so what takes one hour on a single CPU is finished in 2 minutes with a 32-CPU setup. Running parallel code requires lots of memory, some packages allocate up to 4 GByte per parallel client, hence 32 CPUs would require 4x32 = 128 GByte RAM. That is normal for a workstation, but maybe problematic for home computers.

![caret-cubist-train-parallel](https://cloud.githubusercontent.com/assets/2569565/10926311/ddceea6e-824a-11e5-96ad-1b64d1cc9ae4.png)


---

**Additional material**: 

* [R parallel] (https://github.com/tobigithub/R-parallel/wiki) - available R parallel packages 
* [caret WIKI] (http://topepo.github.io/caret/parallel.html) - original caret parallel page
* 

**Source code**: 

*  [caret-parallel-examples] (https://github.com/tobigithub/caret-machine-learning/tree/master/caret-parallel)

----
