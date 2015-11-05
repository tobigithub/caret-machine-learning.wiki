**Cross-validations (CV)** are a possible cure for overfitting. [Overfitting](https://www.google.com/search?q=overfitting) refers to the concept that the model is well built using the test-set, however when an unknown external validation set is applied the model completely fails. The best way to avoid overfitting is always to perform a three-way split 

1. Training set (70% of data)
2. Test set (30% of data)
3. Validation set (+30% of new data)

Some people merge training an test set and just perform cross-validations on them and then use the validation set for "validation". Caret provides for different six different CV methods. Explanations can be found [here](http://machinelearningmastery.com/how-to-estimate-model-accuracy-in-r-using-the-caret-package/).

| Num | Name       | Speed   | Accuracy | Name                           |
|-----|------------|---------|----------|--------------------------------|
| 1   | boot632    | fast    | best     | the .632+ Bootstrap            |
| 2   | LGOCV      | fast    | good     |                                |
| 3   | LOOCV      | slooow  | good     | leave-one-out cross-validation |
| 4   | cv         | fast    | good     |                                |
| 5   | repeatedcv | fast    | good     |                                |
| 6   | boot       | fast    | ok       | bootstrap                      |
| 7   | none       | fastest | no       | none                           |

Speed, of course using no CV (method none) is the fastest, all others are good options and always should be enabled. be aware that depending on your settings method LOOCV maybe 40-fold slower than other methods. 

----
**Examples of all cross-validation methods**

```R
# Single example, no cross-validation
  require(caret); data(BloodBrain); set.seed(123);
  fit1 <- train(bbbDescr, logBBB, "knn"); fit1

# cross-validation example with method boot 
  require(caret); data(BloodBrain); set.seed(123);
  tc <- trainControl(method="boot")
  fit1 <- train(bbbDescr, logBBB, trControl=tc, method="knn");  fit1
```

----
**Links**

* [Overfitting examples](https://www.quora.com/What-is-an-intuitive-explanation-of-overfitting) - some discussions about overfitting 

* [caret CV examples](http://machinelearningmastery.com/how-to-estimate-model-accuracy-in-r-using-the-caret-package/) - simple useful examples to perform caret CVs, each method is explained

* [04_Over_Fitting.R](https://github.com/cran/AppliedPredictiveModeling/blob/master/inst/chapters/04_Over_Fitting.R) - chapter 4 from the caret book, beware example is rather large