Deployment of machine learning (ML) code refers to the approach of storing the learned and validated model and to use it for new predictions. In many cases the can be done of course in the same software with the model loaded. However if the existing code base is in another language or database setup it is preferred to deploy the model there. In R and caret the model has to be saved in variables and RData/rds files, so deployment is somewhat inflexible.

Few ML programs have solutions to deploy code in different languages. The most comprehensive solution is provided by [Dell Statistica](http://documents.software.dell.com/statistica/12.6/dell-statistica-release-notes/new-features/statistica-code-deployment) which allows for export of C++, VB, PMML, C#, SAS or Hadoop code of the model. Unfortunately they decided to cripple Dataminer and only allow for 2 CPU cores to run and no code to export until licensed. So a great feature got forever hidden in the vaults of enterprise deployment. It is not an easy task to write for example an PMML exporter or a C++ or JAVA code that codes a neural net. So have a code converter or module that can be directly integrates is of a huge advantages. Also simple PMML based deployment does not help because the existing framework/code base needs to allow import and use of PMML.  

An exceptional and easy way to deploy/apply machine learning code is based on the [H2O.ai](http://www.h2o.ai/product/flow/) engine. After the model is built code can be directly compiled and used. 

---

**Links**
* [R pmml lib](https://cran.r-project.org/web/packages/pmml/index.html) - An R PMML library for a few ML packages
* [jpmml-r](https://github.com/jpmml/jpmml-r) - A Java based PMML converter
* [qsar.io](https://github.com/vruusmann/qsar.io) - A QSAR example for PPML deployment
* [H2O.ai](http://www.h2o.ai/) - The H2O machine learning package easily deploys JAVA code and models

**Code examples**

* [PMML & caret](https://github.com/search?l=r&q=PMML+caret&type=Code&utf8=%E2%9C%93) - github search on PMML and caret
* [save RDS](http://www.fromthebottomoftheheap.net/2012/04/01/saving-and-loading-r-objects/) - quick save models in RDS files
