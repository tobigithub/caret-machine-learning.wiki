Benchmarks of machine learning algorithms are the salt in the soup of ML. Benchmarks measure the accuracy, the prediction error, execution times and memory requirements and evaluate which algorithms performs best for a given purpose. For example an algorithm could provide superior accuracy with 99.99% but would take years or millions of CPU hours to finish, but such an algorithm is useless for average practical purposes. An algorithm with 95% accuracy but few hours of computation would be acceptable. To cut things short, there needs to be a balance between all required measures. 

The caret package does not discriminate, functions are included no matter how slow or how much memory they require. However many packages are not ready for prime-time or were never intended for fast and accurate machine learning.

----

----

**Links**

* [szilard/benchm-ml](https://github.com/szilard/benchm-ml) - github for scalability, speed and accuracy of machine learning libraries for binary classification including a 10 million data set

* [Delgado paper](http://jmlr.org/papers/v15/delgado14a.html) - Do we Need Hundreds of Classifiers to Solve Real World Classification Problems? 

* [DNN vs RF](http://pubs.acs.org/doi/full/10.1021/ci500747n?src=recsys) - DNNs outperform RFs in QSARs

* [Classifier geometry](http://www.win-vector.com/blog/2014/12/the-geometry-of-classifiers/) - comments on Delgado paper


* [Benchmark RF](http://www.r-bloggers.com/benchmarking-random-forest-implementations/) - comparison of large memory problems

* [caret regression bench](http://technologyhyperboles.blogspot.it/2014/09/comparing-r-caret-models-in-action-and.html) - comparison of caret models for solubility calculation; Does model accuracy always matter more than scalability? [Code on RPub](http://rpubs.com/Isaac/caret_reg)

