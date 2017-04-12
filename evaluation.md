#### overview

A module that provides streamlined and tidy model evaluation, for use with models from *sci-kit learn*. [code](https://github.com/lermana/modeling/blob/master/evaluation.py)

--

#### key functions

Some key functions are:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*five_fold_validation*: automated model evaluation. [docs.](https://github.com/lermana/modeling/wiki/five_fold_validation)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*validate_multiple_models*: *five_fold* for multiple models; returns aggregate results. [docs.](https://github.com/lermana/modeling/wiki/validate_multiple_models)

--

#### additional functions

Additional functions include decomposed routines used by the aforementioned validation functions, as well as some wrappers for sk-learn's *confusion_matrix*, for evaluating the performance of classifiers.

--

#### dependencies
    
This code was written using *Python 3.5*, *Pandas 0.19.2*, *sci-kit learn 0.18.1*, and *NumPy 1.12.0*.	