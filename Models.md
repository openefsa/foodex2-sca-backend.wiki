![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

The FoodEx2 smart coding application is equipped with a series of machine learning models that can suggest a series of terms for each specific problem encountered on the FoodEx2 coding system. In particular, when coding in FoodEx2, three main problems are encounter as follows:
1. Find the base term,
2. Find the facet categories to enable,
3. Find facets for each enabled category.

For each model has been defined the base dataset, on which to train the model, and the problem or objective to solve. The base dataset, containing the historical records collected by EFSA, has been given as input to each model, each of which has created its own logic also taking into account the problem to be solved.

## Historical dataset
The historical dataset is composed of 948398 records coming from different tables. Each record then, is cleaned following the common procedures of NLP and additional ones specific to the FoodEx2 system. The list below shows the most important techniques applied:
* Verified the correctness of the FoodEx2 codes (simple and compound),
* Description of food in lower case,
* Cleaned special characters and other punctuation unnecessary for the analysis,
* Deleted duplicate words for each record,
* Removed stop words.

## Training dataset
Once the historical data has been cleaned, an analysis is performed on it to understand how the records are made and how they can be better filtered in order to not introduce errors that can confuse the models. After this analysis the training dataset presents a total of 633940 records.

For additional information on the dataset's profile check the following [file](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/openefsa/foodex2-sca-backend/profile/cleaned_df_limit_to_20.html).

<p align="right">
   <a href="Base-term-model">Next</a>
</p>
<p align="right">
   <a href="Facets-data">Previous</a>
</p>