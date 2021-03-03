![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

# Data
The following section shows some of the most important information and the data distribution for the facet categories training dataset. 

Information shown in the table below:
* **Original feature** : number of FoodEx2 data extracted from DWH;
* **Cleaned feature** : number of FoodEx2 records after applying cleaning process on original feature data;
* **FoodEx2 domain** : shows the FoodEx2 hierarchies to which the collected data belong;

| Model | V5 | V6 |
| :--- | :---: | :---: |
| Original Feature | 633940 | 1370690 |
| Cleaned Feature | - | 220666 |
| FoodEx2 domain | FoodEx2 facets categories | FoodEx2 facets categories |

## Data distribution
The following bar graph shows the distribution of data for the latest available model. Note that the x- and y-axis views have been limited (to 30 labels and maximum 1000 features respectively) due to the large amount of data contained.
* **x-axis**: foodEx2 code label (maximum 30 labels are printed in the graph);
* **y-axis**: number of samples for each label (maximum 1000 features are shown in the graph).

<p align="center">
    <img src="graphs/v6/data_distribution/cat_distribution.png" alt="Image"/>
</p>

**Note that the _total samples_ in the legend, indicates the total number of rows after applying expansion by facet category (e.g. if a row contains 3 facet categories then it will be expanded over 3 rows with only one category as label).**

**Note that the class _"none"_ and its samples have been removed from the graph shown above. In addition, all records that have _"none"_ as a label will lower the probability of suggesting the remaining classes.**


# Model
The following section shows technical information about the model in charge of predicting FoodEx2 facet categories.

Information shown in the table below:
* **ML Framework** : machine learning framework or software library used for training the model;
* **Model architecture** : type of neural network used;
* **Text classification type** : type of text classifier used (if single or multi label);
* **Number of epochs** : number of completed training iterations;
* **Train/validation split** : fraction of entire dataset used for train and validation;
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
| Train/validation accuracy | 87.38%/??% | ??%/??% |
| Test accuracy* | ??% | ??% |
| Environment | test | test |


***_Note that the test accuracy is not provided due to the unbalanced nature of the training data. This does not allow us, at the moment, to define a representative test dataset to be used for the evaluation of the final model._**

## Learning curves
The following multi-line graph shows the learning curves got from the evaluation against the train and the validation datasets. Note that the learning curves allow us to better understand the minimum number of epochs needed to train the data set (above this number the model will not improve its learning rate resulting in over/under-fitting). Once the minimum number of epochs has been defined, the final model will be trained using the entire dataset (without splitting it into training/validation). This is the final model that will be published.

* **x-axis**: number of epochs iterations;
* **y-axis**: percentage of accuracy for train/val at each epoch.

<p align="center">
    <img src="graphs/v6/learning_curves/cat_learning_curves.png" alt="Image"/>
</p>


<p align="right">
   <a href="Base-term">Next</a>
</p>
<p align="right">
   <a href="F01">Previous</a>
</p>