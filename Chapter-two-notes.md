## Notes on Hand's on machine learning

### Chapter 2  
#### For rememdying class imbalances  

* downsampling - reduces that data by reducing the size of the abundant classes. Say you have 5% yes and 95% no in a data. When the quantity of data is sufficient, this method will keep all cases of the rare result and then randomly sample and equal number of samples in the abundant class. May also reduce computational burden downstream  


* upsampling - using boostrapping/repetition to increase the size of the rare cases. May be useful when the sample is small overall.  


* Synthetic Minority Over-Sampling Technique - a combination of the two methods (SMOTE, Chawla et al, 2002). See also `?caret::trainControl()` or the arguments `weights_column` or `balance_classes` with h2o.  

* Meta-engine - direct engines allows for flexibility, but requires you know the syntax; Meta-engines provide constistency in syntax. Parsnip package and caret are examples of meta-engines.  

#### Resampling
Need a hold out dataset to test how well the model really performs. If you only use metrics from the training data, you'll likely get a biased model. Crossvalidation is the process for testing how well your model performs using multiple holdout datasets. 
 
* K-fold - randomly divide the training data into k-folds of nearly equal size. Fit model on k-1 folds and then check model on remaining fold. Repeat k times, average errors and get an approximation of error we might see on unseen data. 

* Bootstrapping - random sample of data taken with replacement. After a data point is selected for inclusion in the subset, it's still available for further selection. 

* For time-series data, you want to incorporate rolling origina and other ts resampling procedures (Hyndman and Athanascopoulos, 2018). 

#### Bias variance trade-off  

* Bias - difference between expected prediction of model and correct value we are trying to predict. How far are you from the correct value? High bias models are rarely affected by the noise of resampling.

* Variance - error due to variance is the variability of a model prediction for a given data point. Overfitting is a risk.

#### Hyperparameter tuning
* knobs to control the complexity of the ML algorithms and thus the bias-variance trade-off. Most algos have at least 1 parameter.
* Use a grid search to find best hyperparameters to minimize bias-variance trade-off.
* As hyperparameters grow, need sampling based methods and early stopping to help search multidimensional grids

#### Model evaluation
|   | **predicted non-event**  | **predicted non-event** |                 |
|------------------|----------------------|---------------------|-----------------|
| **actual event**     | true positivies (TP) | false negative (FN) | --> Sensitivity |
|**actual non-event** | false positives (FP) | true negative (TN)  | --> Specificity |


* Loss function - metrics that compare predicted values to actual value.  
* Accuracy - how often is classfier correct? (TP + TN)/total
* Precision - How accurately does classifier predict events? TP/(TP + FP) --> diagonal
* Sensitivity (recall) - How accurately does classifier classify actual events? TP/(TP + FN)
* Specificity - How accurately does classifier classify actual non-events TN/(FP + TN)

