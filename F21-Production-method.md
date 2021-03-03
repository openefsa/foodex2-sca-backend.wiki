![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

## Data
The following chapter shows some of the most important information and the data distribution regarding the training dataset.

Information shown in the table below:
* **Features** : number of FoodEx2 data extracted from DWH;
* **FoodEx2 domain** : shows the FoodEx2 hierarchies to which the collected data belong;

| Model | V6 |
| :--- | :---: |
| Features | 1370690 |
| FoodEx2 domain | F21 Production-method |

## Data distribution
The following horizontal bar graph shows the distribution of data for the latest available model. Note that the x- and y-axis views have been limited (to 30 labels and 1000 features respectively) due to the large amount of data contained.
* **Labels**: FoodEx2 code labels (maximum 30 labels are printed in the graph);
* **Samples**: number of samples for each label (maximum 1000 features are shown in the graph);
* **Total samples**: total number of distinct food descriptions and codes available in training dataset;
* **Unique labels**: total numer of unique classes/labels found in the training dataset.

<p align="center">
    <img src="graphs/v6/data_distribution/F21_distribution.png" alt="Image"/>
</p>

**Note that the _total samples_ in the legend, indicates the total number of rows after applying expansion by facet category (e.g. if a row contains 3 facet categories then it will be expanded over 3 rows with only one category as label).**

**Note that the class _"none"_ and its samples have been removed from the graph shown above. In addition, all records that have _"none"_ as a label will lower the probability of suggesting the remaining classes.**

# Model
The following section shows technical information about the model.

Information shown in the table below:
* **ML Framework** : machine learning framework or software library used for training the model;
* **Model architecture** : type of neural network used;
* **Text classification type** : type of text classifier used (if single or multi label);
* **Number of epochs** : number of completed training iterations;
* **Train/val split** : fraction of entire dataset used for train and validation;
* **Val accuracy** : accuracy against validation dataset using custom method;
* **Val precision** : precision against validation dataset using custom method;
* **Val recall** : recall against validation dataset using custom method;
* **Val f-score** : f-score against validation dataset using custom method;
* **Test accuracy** : accuracy against unseen data using custom top-N evaluation method;
* **Environment** : environment on which the model has been released.

For additional information on precision, recall and f-score refer to the following [page](https://en.wikipedia.org/wiki/Precision_and_recall).

| Model | V6 |
| :--- | :---: |
| Date of publication | ??-03-2021 |
| ML Framework | Spacy |
| Model architecture | Simple CNN |
| Text classification type | multi-label |
| Number of epochs | 20 |
| Train/val split | 0.9/0.1 |
| Val accuracy | ??% |
| Val precision | ??% |
| Val recall | ??% |
| Val f-score | ??% |
| Test accuracy* | ??% |
| Environment | test |


***_Note that the test accuracy is not provided due to the unbalanced nature of the training data. This does not allow us, at the moment, to define a representative test dataset to be used for the evaluation of the final model._**

## Learning curves
The following multi-line graph shows the learning curves got from the evaluation against the train and the validation datasets. Note that the learning curves allow us to better understand the minimum number of epochs needed to train the data set (above this number the model will not improve its learning rate resulting in over/under-fitting). Once the minimum number of epochs has been defined, the final model will be trained using the entire dataset (without splitting it into training/validation). This is the final model that will be published.

* **x-axis**: number of epochs iterations;
* **y-axis**: percentage of accuracy for train/val at each epoch.

<p align="center">
    <img src="graphs/v6/learning_curves/F21_learning_curves.png" alt="Image"/>
</p>


<p align="right">
   <a href="F22-Preparation-production-place">Next</a>
</p>
<p align="right">
   <a href="F20-Part-consumed-analysed">Previous</a>
</p>