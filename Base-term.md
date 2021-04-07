![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

# Data
The following chapter shows some of the most important information and the data distribution regarding the training dataset. 

Information shown in the table below:
* **Features** : number of FoodEx2 data extracted from DWH;
* **FoodEx2 domain** : shows the FoodEx2 hierarchies to which the collected data belong;

| / | v.1.0.0 (V5 test) | v.1.0.1 (V6 test) | v.1.0.2 |
| :--- | :---: | :---: | :---: |
| Features | 633940 | 1370690 | 1588981 |
| FoodEx2 domain | Exposure | Exposure | Exposure |

## Data distribution
The following horizontal bar graph shows the distribution of data for the latest available model. Note that the x- and y-axis views have been limited (to 30 labels and 1000 features respectively) due to the large amount of data contained.
* **Labels**: FoodEx2 code labels (maximum 30 labels are printed in the graph);
* **Samples**: number of samples for each label (maximum 1000 features are shown in the graph);
* **Total samples**: total number of distinct food descriptions and codes available in training dataset;
* **Unique labels**: total numer of unique classes/labels found in the training dataset.

<p align="center">
    <img src="graphs/v6/data_distribution/bt_distribution.png" alt="Image"/>
</p>

# Model
The following section shows technical information about the model.

Information shown in the table below:
* **ML Framework** : machine learning framework or software library used for training the model;
* **Model architecture** : type of neural network used;
* **Text classification type** : type of text classifier used (if single or multi label);
* **Number of epochs** : number of completed training iterations;
* **Train/validation split** : fraction of entire dataset used for train and validation;
* **Top-10 train/val accuracy** : accuracy of training and validation using custom top-N evaluation method (the score is given based on the gold's position over the top-N predictions);
* **Train/validation accuracy** : accuracy of training and validation using the framework's built-in evaluation method;
* **Test accuracy** : accuracy against unseen data using custom top-N evaluation method;
* **Environment** : environment on which the model has been released.

| / | v.1.0.0 (V5 test) | v.1.0.1 (V6 test) | v.1.0.2 |
| :--- | :---: | :---: | :---: |
| Date of creation | N/A | N/A | 28-03-2021 |
| Date of publication | 1-10-2020 | N/A | ??-04-2021 |
| ML Framework | Spacy | Spacy | Spacy |
| Model architecture | Simple CNN | Simple CNN | Simple CNN |
| Text classification type | single-label | single-label | single-label |
| Number of epochs | 20 | 20 | 30 |
| Train/validation split | 0.9/0.1 | 0.9/0.1 | 0.9/0.1 |
| Top-10 train/val accuracy | N/A | N/A | ??% |
| Train/validation accuracy | N/A | N/A | 79% |
| Test accuracy* | N/A | N/A | N/A |


***_Note that the test accuracy is not provided due to the unbalanced nature of the training data. This does not allow us, at the moment, to define a representative test dataset to be used for the evaluation of the final model._**

## Learning curves
The following multi-line graph shows the learning curves got from the evaluation against the train and the validation datasets. Note that the learning curves allow us to better understand the minimum number of epochs needed to train the data set (above this number the model will not improve its learning rate resulting in over/under-fitting). Once the minimum number of epochs has been defined, the final model will be trained using the entire dataset (without splitting it into training/validation). This is the final model that will be published.

* **x-axis**: number of epochs iterations;
* **y-axis**: percentage of accuracy for train/val at each epoch.

<p align="center">
    <img src="graphs/v6/learning_curves/bt_learning_curves.png" alt="Image"/>
</p>

<p align="right">
   <a href="Facet-categories">Next</a>
</p>
<p align="right">
   <a href="data">Previous</a>
</p>