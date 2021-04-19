![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

The following section describe the data used for training the FoodEx2 Exposure models.

## Training dataset
Once the original dataset has built, various Natural Language Processing (NLP) functions are applied to each record. The list below shows the most important methods applied:
* Normalise and lower case;
* Verify the correctness of the FoodEx2 codes (simple and compound);
* Clean special characters and punctuation unnecessary for the analysis;
* Remove duplicate words;
* Remove custom sentences (e.g. sentences introduced by data collection tools);
* Remove custom stop words;
* Word lematise (removing tense and plural forms).

Once the original dataset has been cleaned all duplicate records are removed. This is the final training dataset used for training the various models. The following table summarise information about the training dataset:
* **version** : training dataset and models version,
* **foodEx2 domain** : FoodEx2 hierarchies to which the collected data belong,
* **original features** : number of FoodEx2 records extracted from DWH,
* **cleaned features** : number of FoodEx2 records after appling NLP functions listed above. 

| version | foodex2 domain | original features | cleaned features |
| :--- | :---: | :---: | :---: |
| v.1.3 | exposure | 1588981 | 302265 |

# Training dataset per model
The following table summarise information about the training dataset for each model:
* **name** : model's name,
* **version** : version of the training data and model,
* **training features** : number of records used for training the model,
* **classes** : number of FoodEx2 terms (also called classes) covered in the domain model (the total number of terms is extracted from latest catalogue version where the reportable flag is set to 1). 
Plots on the latest models data distribution are available at the following [link](graphs/v11.1/data_distribution/).

| short name | name | version | training features | classes |
| :--- | :--- |:--- | :---: | :---: |
| BT | Base term | v11.1 | 222329 | 2325/4367 |
| CAT | Facet category | v11.1 | 348286 | 26/28 |
| F01 | Source | v11.1 | 1796 | 172/19744 |
| F02 | Part-nature |v11.1 | 3056 | 57/513 |
| F03 | Physical-state | v11.1 | 23915 | 22/23 |
| F04 | Ingredient | v11.1 | 116082 | 1432/4496 |
| F06 | Surrounding-medium | v11.1 | 4144 | 25/27 |
| F07 | Fat-content | v11.1 | 6436 | 119/191 |
| F08 | Sweetening-agent | v11.1 | 2947 | 26/56 |
| F09 | Fortification-agent | v11.1 | 9486 | 45/51 |
| F10 | Qualitative-info | v11.1 | 52089 | 70/81 |
| F11 | Alcohol-content | v11.1 | 467 | 36/191 |
| F12 | Dough-Mass | v11.1 | 282 | 12/33 |
| F17 | Extent-of-cooking | v11.1 | 12859 | 14/15 |
| F18 | Packaging-format | v11.1 | 5914 | 13/17 |
| F19 | Packaging-material | v11.1 | 28549 | 25/34 |
| F20 | Part-consumed-analysed | v11.1 | 10963 | 32/55 |
| F21 | Production-method | v11.1 | 6418 | 11/23 |
| F22 | Preparation-production-place | v11.1 | 18662 | 9/19 |
| F23 | Target-consumer | v11.1 | 16687 | 13/63 |
| F24 | Intended-use | v11.1 | 2073 | 8/11 |
| F25 | Risky-Ingredient | v11.1 | 1317 | 2/6 |
| F26 | Generic-term | v11.1 | 17547 | 2/2 |
| F27 | Source-commodities | v11.1 | 13707 | 361/2482 |
| F28 | Process | v11.1 | 118745 | 130/196 |
| F29 | Purpose-of-raising | v11.1 | 0 | 0/22 |
| F30 | Reproductive-level | v11.1 | 0 | 0/4 |
| F31 | Animal-age-class | v11.1 | 957 | 7/46 |
| F32 | Gender | v11.1 | 1091 | 3/7 |
| F33 | Legislative-classes | v11.1 | 2710 | 44/260 |

<p align="right">
   <a href="expo-models">Next</a>
</p>
<p align="right">
   <a href="expo">Previous</a>
</p>