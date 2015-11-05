**Cross-validations (CV)** are a possible cure for overfitting. [Overfitting](https://www.google.com/search?q=overfitting) refers to the concept that the model is well built using the test-set, however when an unknown external validation set is applied the model completely fails. The best way to avoid overfitting is always to perform a three-way split 

1. Training set (70% of data)
2. Test set (30% of data)
3. Validation set (+30% of new data)

Some people merge training an test set and just perform cross-validations on them and then use the validation set for "validation". Caret provides for different six different CV methods. Explanations can be found [here](http://machinelearningmastery.com/how-to-estimate-model-accuracy-in-r-using-the-caret-package/).

| Num | Name       | Speed   | Accuracy | Name                             |
|-----|------------|---------|----------|--------------------------------  |
| 1   | boot632    | fast    | best     | the .632+ Bootstrap              |
| 2   | LGOCV      | fast    | good     | leave-group-out cross-validation |
| 3   | LOOCV      | slooow  | good     | leave-one-out cross-validation   |
| 4   | cv         | fast    | good     | k-fold cross-validation          |
| 5   | repeatedcv | fast    | good     | repeated 10–fold cross–validation|
| 6   | boot       | fast    | ok       | bootstrap                        |
| 7   | none       | fastest | no       | none                             |

Speed, of course using no CV (method none) is the fastest, all others are good options and always should be enabled. be aware that depending on your settings method LOOCV maybe 40-fold slower than other methods. 

----
**Simple example caret cross-validation methods**

```R
# Single example, no cross-validation
  require(caret); data(BloodBrain); set.seed(123);
  fit1 <- train(bbbDescr, logBBB, "knn"); fit1

# cross-validation example with method boot 
  require(caret); data(BloodBrain); set.seed(123);
  tc <- trainControl(method="boot")
  fit1 <- train(bbbDescr, logBBB, trControl=tc, method="knn");  fit1
```
---

**All six CV-methods in caret**

Now it maybe interesting to see which CV method performs best or to use benchmarks. One can do that sequentially one-by-one which is easier to understand or in a loop which is more human readable. In R we can also use lapply which returns a list or sapply which returns a matrix. Because the results are rather complicated I prefer loops or sequential code.

```R
# All available six cross-validation methods applied  
  require(caret); data(BloodBrain); 
  cvMethods <- c("boot632","LGOCV","LOOCV","cv","repeatedcv", "boot" );
  all <- sapply(cvMethods ,function(x) {set.seed(123); print(x); tc <- trainControl(method=(x))
                    fit1 <- train(bbbDescr, logBBB, trControl=tc, method="knn") }); all 
  all[4, ]

# All caret cross-validation methods applied using lapply (list result) 
  require(caret); data(BloodBrain); 
  cvMethods <- c("boot632","LGOCV","LOOCV","cv","repeatedcv", "boot");
  all <- lapply(cvMethods ,function(x) {set.seed(123); print(x); tc <- trainControl(method=(x))
                    fit1 <- train(bbbDescr, logBBB, trControl=tc, method="knn") })  
  all
```
The latest lapply and sapply method examples gives us a nice view of the different cross-validations at once. So we can see which method performs best, extract the times for performing CVs and do more. Of course such complicated matrices are hard to handle, because they are multi-dimensional. Here assigning single model names and looping trough them may be easier.

````
# output from knn with methods 
# "boot632","LGOCV","LOOCV","cv","repeatedcv", "boot" 

$boot632
  k      RMSE  Rsquared     RMSESD RsquaredSD RMSEApparent RsquaredApparent
1 5 0.6261169 0.3796949 0.06194791 0.08109902    0.5118315        0.5759892
2 7 0.6309545 0.3604967 0.05501889 0.07513075    0.5501905        0.5045239
3 9 0.6274618 0.3647268 0.05570068 0.07982014    0.5553246        0.5003046

$LGOCV
  k      RMSE  Rsquared     RMSESD RsquaredSD
1 5 0.6440043 0.3477878 0.07479655  0.1167694
2 7 0.6316786 0.3646151 0.07119781  0.1048287
3 9 0.6429556 0.3439556 0.07475093  0.1084229

$LOOCV
  k      RMSE  Rsquared
1 5 0.6534103 0.3046407
2 7 0.6309407 0.3429081
3 9 0.6312686 0.3407912

$cv
  k      RMSE  Rsquared     RMSESD RsquaredSD
1 5 0.6263561 0.3639018 0.10689774  0.1614091
2 7 0.6190778 0.3715400 0.09313535  0.1771161
3 9 0.6185242 0.3736528 0.10212162  0.1816342

$repeatedcv
  k      RMSE  Rsquared     RMSESD RsquaredSD
1 5 0.6263561 0.3639018 0.10689774  0.1614091
2 7 0.6190778 0.3715400 0.09313535  0.1771161
3 9 0.6185242 0.3736528 0.10212162  0.1816342

$boot
  k      RMSE  Rsquared     RMSESD RsquaredSD
1 5 0.6926284 0.2654562 0.06194791 0.08109902
2 7 0.6779573 0.2766762 0.05501889 0.07513075
3 9 0.6694440 0.2858237 0.05570068 0.07982014

# "none" can not be included in lapply/sapply
none
  k  RMSE       Rsquared   RMSE SD     Rsquared SD
  5  0.7080781  0.2617369  0.06097704  0.07784421 
  7  0.6934844  0.2785458  0.06193955  0.08353033 
  9  0.6819015  0.2956399  0.05684083  0.07999218 


````


----
**Links**

* [Overfitting examples](https://www.quora.com/What-is-an-intuitive-explanation-of-overfitting) - some discussions about overfitting 

* [caret CV examples](http://machinelearningmastery.com/how-to-estimate-model-accuracy-in-r-using-the-caret-package/) - simple useful examples to perform caret CVs, each method is explained

* [04_Over_Fitting.R](https://github.com/cran/AppliedPredictiveModeling/blob/master/inst/chapters/04_Over_Fitting.R) - chapter 4 from the caret book, beware example is rather large

**Source code**
* [caret-cv-examples](https://github.com/tobigithub/caret-machine-learning/tree/master/caret-cv) - examples from the page above