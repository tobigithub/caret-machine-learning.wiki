The caret package [pre-processing methods](https://topepo.github.io/caret/pre-processing.html) are included for variable cleaning, handling of missing values zero value imputations or exclusion of zero variance variables. Instead of pre-processing data outside the caret::train function (which is possible) it is recommended to use the preprocess command inside train so all the resamples are also processed. 

---

**Available caret pre-processing commands**

| Num | Command            | Task                         | Use                               |
|-----|--------------------|------------------------------|-----------------------------------|
| 1   | dummyVars ()       | Dummy Variables              | shorten training time             |
| 2   | nearZeroVar()      | remove zero variance vars    | avoid training failures           |
| 3   | cor()              | Remove correlated predictors | improve accuracy, faster training |
| 4   | findCorrelation()  | Remove correlated predictors | improve accuracy, faster training |
| 5   | findLinearCombos() | Find linear combinations     | remove rank deficiencies          |
| 6   | preProcess()       | Centering and Scaling        | improve accuracy, faster training |
| 7   | preProcess()       | Imputation                   | avoid training failures           |
| 8   | preProcess()       | Transforming                 | shorten training time             |
| 9   | classDist()        | Class Distance Calculations  | usage for non-linear models       |
---

Links

* [Center&Scale SVM](http://joelcarlson.me/2015/08/18/CentreScale/) - story about centering and scaling an SVM


