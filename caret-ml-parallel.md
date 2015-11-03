Calling caret in parallel mode is very easy. The training function in caret automatically provides the functionality. The only user task is to register a parallel backend and to make sure to un-register it after training.

For example the simplified sequential code (not parallel one CPU core):
```R
require(caret); data(BloodBrain); 
fit1 <- train(bbbDescr, logBBB, "knn"); fit1
```

For example to register 8 cores (no worries if you only have 4) and train in parallel 