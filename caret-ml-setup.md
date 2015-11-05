The installation of caret seems quite simple. However you will notice that installing the most common packages and over 200 dependencies will take a while. For installing just a randomForest with caret or knn that seems fine, lazy loading will usually load them. However when code is hosted on other repositories such as BioConductor, R-Forge etc and requires code compilations and additional dependecies such as python and JAVA a full caret installation can become quite a hazzle.  

---

**Simple caret installation**

```R
# caret simple installation with most methods attached
install.packages("caret", dependencies = c("Imports", "Depends", "Suggests"))
```
Using the "simple caret installation" has two caveats, for example under WINDOWS when using the Microsoft CRAN mirror from [REVO](http://cran.revolutionanalytics.com/) the caret version is usually behind the official CRAN mirror. Although the simplified version will install over 330 packages not all true dependencies will be covered. Many additional 200 packages such a Boruta will ask at run-time to be loaded and then the user has to enter 0 or 1. This can become quite annoying during long runs of all 200 methods or after package updates.

---

**Comfort caret installation**
```R
# installs most of the 340 caret dependencies and
# caret book + seven commonly used but not all of them
mostP <- c("caret", "AppliedPredictiveModeling", "ggplot2", 
		"data.table", "plyr", "knitr", "shiny", "xts", "lattice")
install.packages(mostP, dependencies = c("Imports", "Depends", "Suggests"))
require(caret); sessionInfo();
```
---

**deLuxe caret installation**
```R
# deLuxe setup of caret package with allmost all required caret libraries 
# https://github.com/tobigithub/caret-machine-learning
# Tobias Kind (2015)
 
# installs most of the 340 caret dependencies + seven commonly used but not all of them
mCom <- c("caret", "AppliedPredictiveModeling", "ggplot2", 
                "data.table", "plyr", "knitr", "shiny", "xts", "lattice")
install.packages(mCom, dependencies = c("Imports", "Depends", "Suggests"))          

# then load caret and check which additional libraries 
# covering over 200 models need to be installed
require(caret); sessionInfo();

# use carey getModelInfo() and modelLookup() to obtain all related libraries
caretLibs <- unique(unlist(lapply(getModelInfo(), function(x) x$library)))
install.packages(caretLibs, dependencies = c("Imports", "Depends", "Suggests")) 

```

**Testing if caret works**

```R
require(caret)
sessionInfo()

data(BloodBrain); set.seed(123)
fit1 <- train(bbbDescr, logBBB, "knn"); fit1

# k-Nearest Neighbors 
# 208 samples
# 134 predictors
# and more
````
---

**Package caret use after installation**

Please observe that the libraries are only installed once. There is no need to install the 400 dependent libraries again and again. If caret is used it will be called with: 
```R
library(caret)
#or
require(caret)
````

---


**Additional material**: 

* [caret on CRAN] (https://cran.r-project.org/web/packages/caret/index.html) - download latest binaries of caret
* [R dependencies] (http://blog.revolutionanalytics.com/2014/07/dependencies-of-popular-r-packages.html) - dependencies of popular packages


**Source code**: 

* [caret-setup-examples] (https://github.com/tobigithub/caret-machine-learning/tree/master/caret-setup)
* [miniCRAN] (https://github.com/RevolutionAnalytics/miniCRAN)

----

 