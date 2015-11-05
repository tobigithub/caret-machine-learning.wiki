The R [**caret** package](https://github.com/topepo/caret) is a wrapper for almost all (around 200) machine learning approaches that are covered in R. This includes regression problems and binary and multi-class classifications. Around 200 methods are included as well as routines for data preparation, parallel model training and validation and a number of nifty routines to help during data processing.

![caret-machine-learning-overview](https://cloud.githubusercontent.com/assets/2569565/10949964/64c8f31c-82ea-11e5-9c6c-1689fd9f19e6.PNG)

Every week new ML methods are integrated, there is no discrimination, fast/slow, if there is a model it will eventually find its way into caret. Of course the user could also integrate own methods. The list below shown in the table with call 206 caret models from version 6.058 around 2015. We can of course also programmatically obtain the list which is discussed in the caret setup chapter.
 
---
**Current 206 models covered in caret (v 6.0-58)**

| Num | Model                                                                     | method Argument Value | Type           |
|-----|---------------------------------------------------------------------------|-----------------------|----------------|
| 1   | Boosted Classification Trees                                              | ada                   | Classification |
| 2   | Bagged AdaBoost                                                           | AdaBag                | Classification |
| 3   | AdaBoost.M1                                                               | AdaBoost.M1           | Classification |
| 4   | Adaptive Mixture Discriminant Analysis                                    | amdai                 | Classification |
| 5   | Adaptive-Network-Based Fuzzy Inference System                             | ANFIS                 | Regression     |
| 6   | Model Averaged Neural Network                                             | avNNet                | Dual Use       |
| 7   | Naive Bayes Classifier with Attribute Weighting                           | awnb                  | Classification |
| 8   | Tree Augmented Naive Bayes Classifier with Attribute Weighting            | awtan                 | Classification |
| 9   | Bagged Model                                                              | bag                   | Dual Use       |
| 10  | Bagged MARS                                                               | bagEarth              | Dual Use       |
| 11  | Bagged MARS using gCV Pruning                                             | bagEarthGCV           | Dual Use       |
| 12  | Bagged Flexible Discriminant Analysis                                     | bagFDA                | Classification |
| 13  | Bagged FDA using gCV Pruning                                              | bagFDAGCV             | Classification |
| 14  | Bayesian Additive Regression Trees                                        | bartMachine           | Dual Use       |
| 15  | Bayesian Generalized Linear Model                                         | bayesglm              | Dual Use       |
| 16  | Self-Organizing Map                                                       | bdk                   | Dual Use       |
| 17  | Binary Discriminant Analysis                                              | binda                 | Classification |
| 18  | Boosted Tree                                                              | blackboost            | Dual Use       |
| 19  | Random Forest with Additional Feature Selection                           | Boruta                | Dual Use       |
| 20  | Bayesian Regularized Neural Networks                                      | brnn                  | Regression     |
| 21  | Boosted Linear Model                                                      | BstLm                 | Dual Use       |
| 22  | Boosted Smoothing Spline                                                  | bstSm                 | Dual Use       |
| 23  | Boosted Tree                                                              | bstTree               | Dual Use       |
| 24  | C5.0                                                                      | C5.0                  | Classification |
| 25  | Cost-Sensitive C5.0                                                       | C5.0Cost              | Classification |
| 26  | Single C5.0 Ruleset                                                       | C5.0Rules             | Classification |
| 27  | Single C5.0 Tree                                                          | C5.0Tree              | Classification |
| 28  | Conditional Inference Random Forest                                       | cforest               | Dual Use       |
| 29  | CHi-squared Automated Interaction Detection                               | chaid                 | Classification |
| 30  | SIMCA                                                                     | CSimca                | Classification |
| 31  | Conditional Inference Tree                                                | ctree                 | Dual Use       |
| 32  | Conditional Inference Tree                                                | ctree2                | Dual Use       |
| 33  | Cubist                                                                    | cubist                | Regression     |
| 34  | Dynamic Evolving Neural-Fuzzy Inference System                            | DENFIS                | Regression     |
| 35  | Stacked AutoEncoder Deep Neural Network                                   | dnn                   | Dual Use       |
| 36  | Linear Distance Weighted Discrimination                                   | dwdLinear             | Classification |
| 37  | Distance Weighted Discrimination with Polynomial Kernel                   | dwdPoly               | Classification |
| 38  | Distance Weighted Discrimination with Radial Basis Function Kernel        | dwdRadial             | Classification |
| 39  | Multivariate Adaptive Regression Spline                                   | earth                 | Dual Use       |
| 40  | Extreme Learning Machine                                                  | elm                   | Dual Use       |
| 41  | Elasticnet                                                                | enet                  | Regression     |
| 42  | Ensemble Partial Least Squares Regression                                 | enpls                 | Regression     |
| 43  | Ensemble Partial Least Squares Regression with Feature Selection          | enpls.fs              | Regression     |
| 44  | Tree Models from Genetic Algorithms                                       | evtree                | Dual Use       |
| 45  | Random Forest by Randomization                                            | extraTrees            | Dual Use       |
| 46  | Flexible Discriminant Analysis                                            | fda                   | Classification |
| 47  | Fuzzy Rules Using Genetic Cooperative-Competitive Learning and Pittsburgh | FH.GBML               | Classification |
| 48  | Fuzzy Inference Rules by Descent Method                                   | FIR.DM                | Regression     |
| 49  | Ridge Regression with Variable Selection                                  | foba                  | Regression     |
| 50  | Fuzzy Rules Using Chi's Method                                            | FRBCS.CHI             | Classification |
| 51  | Fuzzy Rules with Weight Factor                                            | FRBCS.W               | Classification |
| 52  | Simplified TSK Fuzzy Rules                                                | FS.HGD                | Regression     |
| 53  | Generalized Additive Model using Splines                                  | gam                   | Dual Use       |
| 54  | Boosted Generalized Additive Model                                        | gamboost              | Dual Use       |
| 55  | Generalized Additive Model using LOESS                                    | gamLoess              | Dual Use       |
| 56  | Generalized Additive Model using Splines                                  | gamSpline             | Dual Use       |
| 57  | Gaussian Process                                                          | gaussprLinear         | Dual Use       |
| 58  | Gaussian Process with Polynomial Kernel                                   | gaussprPoly           | Dual Use       |
| 59  | Gaussian Process with Radial Basis Function Kernel                        | gaussprRadial         | Dual Use       |
| 60  | Stochastic Gradient Boosting                                              | gbm                   | Dual Use       |
| 61  | Multivariate Adaptive Regression Splines                                  | gcvEarth              | Dual Use       |
| 62  | Fuzzy Rules via MOGUL                                                     | GFS.FR.MOGUL          | Regression     |
| 63  | Fuzzy Rules Using Genetic Cooperative-Competitive Learning                | GFS.GCCL              | Classification |
| 64  | Genetic Lateral Tuning and Rule Selection of Linguistic Fuzzy Systems     | GFS.LT.RS             | Regression     |
| 65  | Fuzzy Rules via Thrift                                                    | GFS.THRIFT            | Regression     |
| 66  | Generalized Linear Model                                                  | glm                   | Dual Use       |
| 67  | Boosted Generalized Linear Model                                          | glmboost              | Dual Use       |
| 68  | glmnet                                                                    | glmnet                | Dual Use       |
| 69  | Generalized Linear Model with Stepwise Feature Selection                  | glmStepAIC            | Dual Use       |
| 70  | Generalized Partial Least Squares                                         | gpls                  | Classification |
| 71  | Heteroscedastic Discriminant Analysis                                     | hda                   | Classification |
| 72  | High Dimensional Discriminant Analysis                                    | hdda                  | Classification |
| 73  | Hybrid Neural Fuzzy Inference System                                      | HYFIS                 | Regression     |
| 74  | Independent Component Regression                                          | icr                   | Regression     |
| 75  | C4.5-like Trees                                                           | J48                   | Classification |
| 76  | Rule-Based Classifier                                                     | JRip                  | Classification |
| 77  | Partial Least Squares                                                     | kernelpls             | Dual Use       |
| 78  | k-Nearest Neighbors                                                       | kknn                  | Dual Use       |
| 79  | k-Nearest Neighbors                                                       | knn                   | Dual Use       |
| 80  | Polynomial Kernel Regularized Least Squares                               | krlsPoly              | Regression     |
| 81  | Radial Basis Function Kernel Regularized Least Squares                    | krlsRadial            | Regression     |
| 82  | Least Angle Regression                                                    | lars                  | Regression     |
| 83  | Least Angle Regression                                                    | lars2                 | Regression     |
| 84  | The lasso                                                                 | lasso                 | Regression     |
| 85  | Linear Discriminant Analysis                                              | lda                   | Classification |
| 86  | Linear Discriminant Analysis                                              | lda2                  | Classification |
| 87  | Linear Regression with Backwards Selection                                | leapBackward          | Regression     |
| 88  | Linear Regression with Forward Selection                                  | leapForward           | Regression     |
| 89  | Linear Regression with Stepwise Selection                                 | leapSeq               | Regression     |
| 90  | Robust Linear Discriminant Analysis                                       | Linda                 | Classification |
| 91  | Linear Regression                                                         | lm                    | Regression     |
| 92  | Linear Regression with Stepwise Selection                                 | lmStepAIC             | Regression     |
| 93  | Logistic Model Trees                                                      | LMT                   | Classification |
| 94  | Localized Linear Discriminant Analysis                                    | loclda                | Classification |
| 95  | Bagged Logic Regression                                                   | logicBag              | Dual Use       |
| 96  | Boosted Logistic Regression                                               | LogitBoost            | Classification |
| 97  | Logic Regression                                                          | logreg                | Dual Use       |
| 98  | Least Squares Support Vector Machine                                      | lssvmLinear           | Classification |
| 99  | Least Squares Support Vector Machine with Polynomial Kernel               | lssvmPoly             | Classification |
| 100 | Least Squares Support Vector Machine with Radial Basis Function Kernel    | lssvmRadial           | Classification |
| 101 | Learning Vector Quantization                                              | lvq                   | Classification |
| 102 | Model Tree                                                                | M5                    | Regression     |
| 103 | Model Rules                                                               | M5Rules               | Regression     |
| 104 | Mixture Discriminant Analysis                                             | mda                   | Classification |
| 105 | Maximum Uncertainty Linear Discriminant Analysis                          | Mlda                  | Classification |
| 106 | Multi-Layer Perceptron                                                    | mlp                   | Dual Use       |
| 107 | Multi-Layer Perceptron                                                    | mlpWeightDecay        | Dual Use       |
| 108 | Penalized Multinomial Regression                                          | multinom              | Classification |
| 109 | Naive Bayes                                                               | nb                    | Classification |
| 110 | Naive Bayes Classifier                                                    | nbDiscrete            | Classification |
| 111 | Semi-Naive Structure Learner Wrapper                                      | nbSearch              | Classification |
| 112 | Neural Network                                                            | neuralnet             | Regression     |
| 113 | Neural Network                                                            | nnet                  | Dual Use       |
| 114 | Non-Negative Least Squares                                                | nnls                  | Regression     |
| 115 | Tree-Based Ensembles                                                      | nodeHarvest           | Dual Use       |
| 116 | Oblique Trees                                                             | oblique.tree          | Classification |
| 117 | Single Rule Classification                                                | OneR                  | Classification |
| 118 | Oblique Random Forest                                                     | ORFlog                | Classification |
| 119 | Oblique Random Forest                                                     | ORFpls                | Classification |
| 120 | Oblique Random Forest                                                     | ORFridge              | Classification |
| 121 | Oblique Random Forest                                                     | ORFsvm                | Classification |
| 122 | Optimal Weighted Nearest Neighbor Classifier                              | ownn                  | Classification |
| 123 | Nearest Shrunken Centroids                                                | pam                   | Classification |
| 124 | Parallel Random Forest                                                    | parRF                 | Dual Use       |
| 125 | Rule-Based Classifier                                                     | PART                  | Classification |
| 126 | partDSA                                                                   | partDSA               | Dual Use       |
| 127 | Neural Networks with Feature Extraction                                   | pcaNNet               | Dual Use       |
| 128 | Principal Component Analysis                                              | pcr                   | Regression     |
| 129 | Penalized Discriminant Analysis                                           | pda                   | Classification |
| 130 | Penalized Discriminant Analysis                                           | pda2                  | Classification |
| 131 | Penalized Linear Regression                                               | penalized             | Regression     |
| 132 | Penalized Linear Discriminant Analysis                                    | PenalizedLDA          | Classification |
| 133 | Penalized Logistic Regression                                             | plr                   | Classification |
| 134 | Partial Least Squares                                                     | pls                   | Dual Use       |
| 135 | Partial Least Squares Generalized Linear Models                           | plsRglm               | Dual Use       |
| 136 | Ordered Logistic or Probit Regression                                     | polr                  | Classification |
| 137 | Projection Pursuit Regression                                             | ppr                   | Regression     |
| 138 | Greedy Prototype Selection                                                | protoclass            | Classification |
| 139 | Knn regression via sklearn.neighbors.KNeighborsRegressor                  | pythonKnnReg          | Regression     |
| 140 | Quadratic Discriminant Analysis                                           | qda                   | Classification |
| 141 | Robust Quadratic Discriminant Analysis                                    | QdaCov                | Classification |
| 142 | Quantile Random Forest                                                    | qrf                   | Regression     |
| 143 | Quantile Regression Neural Network                                        | qrnn                  | Regression     |
| 144 | Random Forest                                                             | ranger                | Dual Use       |
| 145 | Radial Basis Function Network                                             | rbf                   | Dual Use       |
| 146 | Radial Basis Function Network                                             | rbfDDA                | Dual Use       |
| 147 | Regularized Discriminant Analysis                                         | rda                   | Classification |
| 148 | Relaxed Lasso                                                             | relaxo                | Regression     |
| 149 | Random Forest                                                             | rf                    | Dual Use       |
| 150 | Random Ferns                                                              | rFerns                | Classification |
| 151 | Factor-Based Linear Discriminant Analysis                                 | RFlda                 | Classification |
| 152 | Random Forest Rule-Based Model                                            | rfRules               | Dual Use       |
| 153 | Ridge Regression                                                          | ridge                 | Regression     |
| 154 | Random k-Nearest Neighbors                                                | rknn                  | Dual Use       |
| 155 | Random k-Nearest Neighbors with Feature Selection                         | rknnBel               | Dual Use       |
| 156 | Robust Linear Model                                                       | rlm                   | Regression     |
| 157 | Robust Mixture Discriminant Analysis                                      | rmda                  | Classification |
| 158 | ROC-Based Classifier                                                      | rocc                  | Classification |
| 159 | Rotation Forest                                                           | rotationForest        | Classification |
| 160 | Rotation Forest                                                           | rotationForestCp      | Classification |
| 161 | CART                                                                      | rpart                 | Dual Use       |
| 162 | CART                                                                      | rpart2                | Dual Use       |
| 163 | Cost-Sensitive CART                                                       | rpartCost             | Classification |
| 164 | Quantile Regression with LASSO penalty                                    | rqlasso               | Regression     |
| 165 | Non-Convex Penalized Quantile Regression                                  | rqnc                  | Regression     |
| 166 | Regularized Random Forest                                                 | RRF                   | Dual Use       |
| 167 | Regularized Random Forest                                                 | RRFglobal             | Dual Use       |
| 168 | Robust Regularized Linear Discriminant Analysis                           | rrlda                 | Classification |
| 169 | Robust SIMCA                                                              | RSimca                | Classification |
| 170 | Relevance Vector Machines with Linear Kernel                              | rvmLinear             | Regression     |
| 171 | Relevance Vector Machines with Polynomial Kernel                          | rvmPoly               | Regression     |
| 172 | Relevance Vector Machines with Radial Basis Function Kernel               | rvmRadial             | Regression     |
| 173 | Subtractive Clustering and Fuzzy c-Means Rules                            | SBC                   | Regression     |
| 174 | Shrinkage Discriminant Analysis                                           | sda                   | Classification |
| 175 | Stepwise Diagonal Linear Discriminant Analysis                            | sddaLDA               | Classification |
| 176 | Stepwise Diagonal Quadratic Discriminant Analysis                         | sddaQDA               | Classification |
| 177 | Sparse Distance Weighted Discrimination                                   | sdwd                  | Classification |
| 178 | Partial Least Squares                                                     | simpls                | Dual Use       |
| 179 | Fuzzy Rules Using the Structural Learning Algorithm on Vague Environment  | SLAVE                 | Classification |
| 180 | Stabilized Linear Discriminant Analysis                                   | slda                  | Classification |
| 181 | Sparse Mixture Discriminant Analysis                                      | smda                  | Classification |
| 182 | Stabilized Nearest Neighbor Classifier                                    | snn                   | Classification |
| 183 | Sparse Linear Discriminant Analysis                                       | sparseLDA             | Classification |
| 184 | Sparse Partial Least Squares                                              | spls                  | Dual Use       |
| 185 | Linear Discriminant Analysis with Stepwise Feature Selection              | stepLDA               | Classification |
| 186 | Quadratic Discriminant Analysis with Stepwise Feature Selection           | stepQDA               | Classification |
| 187 | Supervised Principal Component Analysis                                   | superpc               | Regression     |
| 188 | Support Vector Machines with Boundrange String Kernel                     | svmBoundrangeString   | Dual Use       |
| 189 | Support Vector Machines with Exponential String Kernel                    | svmExpoString         | Dual Use       |
| 190 | Support Vector Machines with Linear Kernel                                | svmLinear             | Dual Use       |
| 191 | Support Vector Machines with Linear Kernel                                | svmLinear2            | Dual Use       |
| 192 | Support Vector Machines with Polynomial Kernel                            | svmPoly               | Dual Use       |
| 193 | Support Vector Machines with Radial Basis Function Kernel                 | svmRadial             | Dual Use       |
| 194 | Support Vector Machines with Radial Basis Function Kernel                 | svmRadialCost         | Dual Use       |
| 195 | Support Vector Machines with Class Weights                                | svmRadialWeights      | Classification |
| 196 | Support Vector Machines with Spectrum String Kernel                       | svmSpectrumString     | Dual Use       |
| 197 | Tree Augmented Naive Bayes Classifier                                     | tan                   | Classification |
| 198 | Tree Augmented Naive Bayes Classifier Structure Learner Wrapper           | tanSearch             | Classification |
| 199 | Bagged CART                                                               | treebag               | Dual Use       |
| 200 | Variational Bayesian Multinomial Probit Regression                        | vbmpRadial            | Classification |
| 200 | Variational Bayesian Multinomial Probit Regression | vbmpRadial    | Classification | vbmp          | estimateTheta             |
| 201 | Partial Least Squares                              | widekernelpls | Dual Use       | pls           | ncomp                     |
| 202 | Wang and Mendel Fuzzy Rules                        | WM            | Regression     | frbs          | num.labels, type.mf       |
| 203 | Weighted Subspace Random Forest                    | wsrf          | Classification | wsrf          | mtry                      |
| 204 | eXtreme Gradient Boosting                          | xgbLinear     | Dual Use       | xgboost       | nrounds, lambda, alpha    |
| 205 | eXtreme Gradient Boosting                          | xgbTree       | Dual Use       | xgboost, plyr | nrounds, max_depth, eta   |
| 206 | Self-Organizing Maps                               | xyf           | Dual Use       | kohonen       | xdim, ydim, xweight, topo |
---
 

**Additional material**: 

* [R parallel] (https://topepo.github.io/caret/modelList.html) - available R models in caret (online)
* [caret info] (http://machinelearningmastery.com/caret-r-package-for-applied-predictive-modeling/) - more info about caret features and interview with Max Kuhn

**Source code**: 

*  [caret-setup] (https://github.com/tobigithub/caret-machine-learning/tree/master/caret-setup) - the caret_6.0-58 model list as CSV file

----
