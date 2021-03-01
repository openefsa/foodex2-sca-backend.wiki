![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

The FoodEx2 smart coding application is equipped with a series of machine learning models that can suggest a series of terms for each specific problem encountered on the FoodEx2 coding system. 

Each model has been trained with data coming from the EFSA's datawerehouse (containing all the data submitted by the data providers during repoting period). 

This section explains the procedures used to create the dataset used to train the models.

## Original dataset
The original dataset is composed of different records coming from the EFSA's Data Warehouse. More specifically the consumtpion, EU menu and food data have been extracted. In addition, only food terms that can be reported on the _"reporting"_ and _"exposure"_ hierearchies have been kept, leaving out all feed data or other records which are currently labeled as _"deprecated"_ on **FoodEx2 MTX (Matrix catalogue 11.2**. 

**_For additional information on this catalogue check the following [link](). Please note that the catalogue will be updated only when retraining the models._**

EFSA's plan is to update the original dataset whenever new large amounts of data are submitted that could improve model's accuracy (refer to the [models](Models) section for more information).

## Training dataset
Once the original dataset has built, various Natural Language Processing (NLP) techniques are applied to each record. The list below shows the most important methods applied:
* Normalise and lower case;
* Verify the correctness of the FoodEx2 codes (simple and compound);
* Clean special characters and punctuation unnecessary for the analysis;
* Remove duplicate words;
* Remove custom sentences (e.g. sentences introduced by tools like Interpreting and checking tool ([ICT]()));
* Remove custom stop words;
* Word lematise (removing tense and plural forms).

Once the original dataset has been cleaned all duplicate records are removed (find [here](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/openefsa/foodex2-sca-backend/profile/cleaned_df_limit_to_20.html) additional information on the cleaned dataset). This is the final training dataset used for training the various models.


<p align="right">
   <a href="base-term-data">Next</a>
</p>
<p align="right">
   <a href="introduction">Previous</a>
</p>