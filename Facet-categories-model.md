![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

The following section shows technical information about the model in charge of predicting FoodEx2 facet categories.

## Model
The information shown are:
* **ML Framework** : machine learning framework or software library used for training the model;
* **Model architecture** : type of neural network used;
* **Text classification type** : type of text classifier used (if single or multi label);
* **Number of epochs** : number of completed training iterations;
* **Train/validation split** : fraction of entire dataset used for train and validation;
* **Top-10 train/val accuracy** : accuracy of training and validation using custom top-N evaluation method (the score is given based on the gold's position over the top-N predictions);
* **Train/validation accuracy** : accuracy of training and validation using the framework's built-in evaluation method;
* **Test accuracy** : accuracy against unseen data using custom top-N evaluation method;
* **Environment** : environment on which the model has been released.

| Model | V5 | V6 |
| :--- | :---: | :---: |
| Date of publication | 1-10-2020 | ??-03-2021 |
| ML Framework | Spacy | Spacy |
| Model architecture | Simple CNN | Simple CNN |
| Text classification type | multi-label | multi-label |
| Number of epochs | 20 | 20 |
| Train/validation split | 0.9/0.1 | 0.9/0.1 |
| Top-10 train/val accuracy | ??% / ??% | ??% / ??% |
| Train/validation accuracy | 87.38%/??% | ??%/??% |
| Test accuracy* | ??% | ??% |
| Environment | test | test |


***_Note that the test accuracy is not provided due to the unbalanced nature of the training data. This does not allow us, at the moment, to define a representative test dataset to be used for the evaluation of the final model._**

### Learning curves
The following multi-line graph shows the learning curves got from the evaluation against the train and the validation datasets.
* **x-axis**: number of epochs iterations;
* **y-axis**: percentage of accuracy for train/val at each epoch.

<p align="center">
    <img src="graphs/v6/learning_curves/cat_learning_curves.png" alt="Image"/>
</p>


<p align="right">
   <a href="Base-term-model">Next</a>
</p>
<p align="right">
   <a href="Facets-model">Previous</a>
</p>