**Note**: these docs. are in the process of being edited.

*five_fold_validation*: allows for automated model evaluation. 

--

*Input*: 

`model_func` 
* uninstantiated sci-kit learn model object

`X`
* Pandas DataFrame of features to be used for prediction

`Y` 
* Pandas Series or DataFrame of values to be predicted

`params_list (optional)`
* list of dictionaries of fashion {param_name: value}

--

Example `model_func` and `params_list` args:

![five_fold_input](images/single_args.png)

--

*Returns*: 

* DataFrame of: train and test accuracies, for each trial, for each params set
* 5 trials in total, with data split into 5 shuffled, stratified folds

--

Example results:

![five_rold_results](images/single_results.png)