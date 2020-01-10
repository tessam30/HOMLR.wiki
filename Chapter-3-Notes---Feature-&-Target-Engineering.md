### Target Engineering
* Use this to transform response variable to a different type of distribution. For example, long tails can be problematic with parametric models. 

#### Options - Log transformation or Box-Cox
* For skewed variables can use a log transformation
* Set up a __recipe__ package to add these to a processing pipeline. `ames_recipe <- recipe(Sale_Price ~ ., data = ames_train) %>% step_log(all_outcomes())` . 
* Box Cox transformation will find an appropriate transformation from a family of power transformations that will transform variable as close as possible to a normal distribution.
* _If you have negative values in your response, you can use the Yeo-Johnson transformation_ `step_YeoJohnson()` . 

#### Missing values
* visualize missing values using the `visdat::vis_miss()` function. 
* `vis_miss(AmesHousing::ames_raw, cluster = TRUE)` . 
* if you have to do imputation, use the KNN or Bagged Trees imputation method for more robust imputation results

#### Feature Filtering
* drop zero and near-zero variance variables. Do not give any information. Variation is information.
* add `step_zv()` and `step_nzv()` to the `ames_recipe` to remove zero or near-zero features

#### Skewness & Standardization
* Target variables can be batch normalized through Box-Cox or Yeo-Johnson transformation
* Standardize variables (Center and scale) so there is a common comparable unit of measurement across all the variables.

#### Lumping (for Categoricals) & Dummy Encoding
* May need to lump categories with few entries. 
* For dummy encoding - may need all predictor variables to be numeric
* __one-hot encoding__ - transpose categorical variables so that each level of the feature is represented as a boolean value
* To get full rank encoding (invertible matrix / no perfect collinearity), need to drop one of the levels. __dummy encoding__
* use `step_dummy()` or `step_dummy(df, one_hot = TRUE)`

#### Label Encoding
* Be careful in how this is done. If features are ordinal in nature (very poor --> very excellent) it may make sense. 


#### Implementation Steps
1) If using Box-Cox, don't center data first. use the Yeo-Johnson transformation to not have to worry about this.
2) lump infrequent categories together before one-hot/dummy encoding
3) standardize numeric features
4) common to do dimension reduction on numeric features

Typical steps
1) filter out zero or near-zero variance features
2) impute if required
3) normalize to resolve numeric feature skewness
4) standardize numeric features
5) dimension reduction on numeric features
6) one-hot or dummy encode categorical features

__Date Leakage__: information from outside the training data set is used to create the model. Feature engineering should be done in isolation of each resampling iteration.

#### Main steps
1. recipe: where you define your feature engineering steps to create your blueprint.
2. prepare: estimate feature engineering parameters based on training data.
3. bake: apply the blueprint to new data.

