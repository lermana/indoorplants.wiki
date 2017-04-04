**five_fold_validation**: allows for automated model evaluation. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Input*: 

		- model_func: uninstantiated sci-kit learn model object
		- X: Pandas DataFrame of features to be used for prediction
		- Y: Pandas Series or DataFrame of values to be predicted
		- params_list (optional): list of dictionaries of fashion {param_name: value}

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Returns*: 

		- DataFrame of: train and test accuracies, for each trial, for each params set
		- 5 trials in total, with data split into 5 shuffled, stratified folds
