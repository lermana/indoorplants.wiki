Allows for automated model evaluation. 

--

#### Input

* *model_func*: uninstantiated scikit-learn model object

* *X*: Pandas DataFrame containing features to be used for prediction

* *y*: Pandas Series or DataFrame containing responses

* *problem*: specify 'reg' for regression or 'clf' for classification

* *params_list* (optional): list of dictionaries of fashion {param_name: value}

* *scaler_obj* (optional): uninstantiated scikit-learn scaler object (isolated scaling within train & test data)

Example function call:

![five_fold_input](images/single_args.png)

--

**Returns**: 

* DataFrame of: train and test accuracies, precision, recall, and f1 score, for each trial, for each params set
* Provides 5-fold, shuffled (and stratified, if 'clf' passed) cross-validation

Example results:

![five_rold_results](images/single_results.png)