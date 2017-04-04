**five_fold_validation**: allows for automated model evaluation. 

*Input*: 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`model_func` 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* uninstantiated sci-kit learn model object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`X`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Pandas DataFrame of features to be used for prediction

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Y` 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Pandas Series or DataFrame of values to be predicted

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`params_list (optional)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* list of dictionaries of fashion {param_name: value}


*Returns*: 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* DataFrame of: train and test accuracies, for each trial, for each params set
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* 5 trials in total, with data split into 5 shuffled, stratified folds
