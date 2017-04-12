### Overview

The _mushroom_classification_ notebook in this repo details my attempts to classify a given mushroom, as represented by a number of different features, as either poisonous or edible. [code](https://github.com/lermana/modeling/blob/master/mushroom_classification.ipynb)

### In more detail

The data proved clean and robust: it was not difficult to train an accurate model. Additionally, as all provided features were categorical in nature, no preprocessing aside from dummy encoding was required. I evaluated a variety of different classification models and for various reasons came out prefering Logistic Regression for this task, as is detailed in the notebook.

An important next step would be to look deeper into decision boundaries and predicted probabilities. The model tuning performed here involved adjusting model fit, or to put it another way, tailoring the model to the data. Not covered here was a real tailoring to a particular business objective, which in this case would mean esnuring that our final model had been optimized toward providing high *recall*: it would be much better for a mushroom to be erroneously classified as poionsonous than it would for a mushroom to be mistakenly labeled as edible. 

And finally, in this analysis we consider poinsonous to be the positive class, which, as the edible and poisonous classes are well-balanced, likely did not make a tremendous difference. A more thorough analysis would involve looking at two sets of results: first, with one class as the positive class, and then the other way around. This is vital when dealing with imbalanced classes and is in general a good practice to follow. 

 ### Data

The original source for this data set was the *UC Irvine* ML archive, with this particular dataset being located at:
https://archive.ics.uci.edu/ml/datasets/Mushroom

For whatever reason, at the time of this writing, I can not access the archive. I instead wrote my program to access the dataset from *Kaggle*, at:
https://www.kaggle.com/uciml/mushroom-classification

You will need a Kaggle account to pull the data this way.

### Dependencies

The code here was written using Python 3, with *Pandas* and *scikit-learn* (.18) as heavy dependencies. 

Additionally, the notebook requires the import of *evaluation*, a module I put together to help with the evaluation of machine-learning models, and which is included in this repo. [docs](https://github.com/lermana/modeling/wiki/evaluation)

Cheers,

Abe