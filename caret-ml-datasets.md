There are a number of data sets included in the caret library, but many other examples play around traditional R data sets such as the iris data. A vast resource of machine learning data sets is the [UCI ML archive](https://archive.ics.uci.edu/ml/datasets.html) which covers over 350 different datasets.
Generally it is important to know first if the data set is geared towards classifications or regressions. Secondly input (x) and output (y) variables need to be known, plus of they are categorial (A,B,C) or continuous (1,2,3) variables. Furthermore it is important to know what the dimension/size is to avoid extremely long examples in the beginning. This is not intended as a comprehensive collection, but rather a quick pointer for practitioners.

----

**Show all available data sets loaded**

````R
# show all available data sets installed
library(caret); library(datasets); library(AppliedPredictiveModeling); library(mlbench); data();

# Data sets in package ‘AppliedPredictiveModeling’:
# ChemicalManufacturingProcess                          Chemical Manufacturing Process Data
# abalone                                               Abalone Data
# bio (hepatic)                                         Hepatic Injury Data
# cars2012 (FuelEconomy)                                Fuel Economy Data
# chem (hepatic)                                        Hepatic Injury Data
# classes (twoClassData)                                Two Class Example Data
# concrete                                              Compressive Strength of Concrete from Yeh (1998)
# ...
````

---
**Quick instructions to work with the data sets**

```R
# load the dataset
data(iris)
# get the dimension of the dataset
dim(iris)
## [1] 150   5
# get the class name (here data frame)  to choose correct operators
class(iris)
## [1] "data.frame"

# invoke simple data viewer
View(iris)
# invoke the useless editor
edit(iris)
# get the data structure
str(iris)
> str(iris)
##'data.frame':   150 obs. of  5 variables:
## $ Sepal.Length: num  5.1 4.9 4.7 4.6 5 5.4 4.6 5 4.4 4.9 ...
## $ Sepal.Width : num  3.5 3 3.2 3.1 3.6 3.9 3.4 3.4 2.9 3.1 ...
## $ Petal.Length: num  1.4 1.4 1.3 1.5 1.4 1.7 1.4 1.5 1.4 1.5 ...
## $ Petal.Width : num  0.2 0.2 0.2 0.2 0.2 0.4 0.3 0.2 0.2 0.1 ...
## $ Species     : Factor w/ 3 levels "setosa","versicolor",..: 1 1 
```


```R
# load the package that contains the data
require(caret)
# load the mdrr regression data set 
data(mdrr)
# view y-factor (View(mdrr) does not work)
View(mdrrClass)
# get dimension of mdrrClass
length(mdrrClass)
## [1] 528
dim(mdrrDescr)
## [1] 528 342

````

---

**LINKS**

* [mlbench data sets](https://cran.r-project.org/web/packages/mlbench/index.html) - R mlbench package which covers many data sets
* [caret data sets](https://cran.r-project.org/web/packages/caret/caret.pdf) - R caret PDF contains detailed info about the caret specific sets
* [caret WIKI](http://topepo.github.io/caret/datasets.html) - quick description of caret sets
* [ApplPredMod data sets](https://cran.r-project.org/web/packages/AppliedPredictiveModeling/AppliedPredictiveModeling.pdf) - from the compendium book Applied Predictive Modeling
* [UCI sets](https://archive.ics.uci.edu/ml/datasets.html) - general collection (many already converted to R)
