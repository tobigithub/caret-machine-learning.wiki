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

