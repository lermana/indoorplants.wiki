**Note**: these docs. are in the process of being edited.

runs *five_fold_model_validation* for multiple models. 

--

*Input*: 

* almost identical to *five_fold_validation*
* except you must pass an iterator of uninstantiated model objects to `model_funcs`, as opposed to just one model object
* note that all models provided will use the same params_list if one is provided

--

Example `model_funcs` and `params_list` args:

![five_fold_input](images/multi_args.png)

--

*Returns*: 

* Similar to *five_fold_validation*, except each model gets its own set of columns

--

Example results:

![five_fold_input](images/multi_results.png)