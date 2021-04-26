![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

The following section describe the data used for training the FoodEx2 Exposure models.

### Training dataset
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

### Training dataset per model
The following table summarise information about the training dataset for each model:
* **name** : model's name,
* **version** : version of the training data and model,
* **training features** : number of records used for training the model,
* **classes** : number of FoodEx2 terms (also called classes) covered in the domain model (the total number of terms is extracted from latest catalogue version where the reportable flag is set to 1). 

_Click on the short name link to see the plot of the data distribution for that specific model._

| short name | name | version | training features | classes |
| :--- | :--- |:--- | :---: | :---: |
| [BT](graphs/v11.2/BT_dist.png) | Base term | 11.1<br>11.2 | 222329<br>223481 | 2325/4367<br>2468/4367 |
| [CAT](graphs/v11.2/CAT_dist.png) | Facet category | 11.1<br>11.2 | 348286<br>352738 | 26/28<br>28/28 |
| [F01](graphs/v11.2/F01_dist.png) | Source | 11.1<br>11.2 | 1796<br>2417 | 172/19744<br>209/19744 |
| [F02](graphs/v11.2/F02_dist.png) | Part-nature |v11.1<br>v11.2 | 3056<br>3600 | 57/513<br>69/513 |
| [F03](graphs/v11.2/F03_dist.png) | Physical-state | 11.1<br>11.2 | 23915<br>24126 | 22/23<br>22/23 |
| [F04](graphs/v11.2/F04_dist.png) | Ingredient | 11.1<br>11.2 | 116082<br>116795 | 1432/4496<br>1520/4496 |
| [F06](graphs/v11.2/F06_dist.png) | Surrounding-medium | 11.1<br>11.2 | 4144<br>4151 | 25/27<br>25/27 |
| [F07](graphs/v11.2/F07_dist.png) | Fat-content | 11.1<br>11.2 | 6436<br>6454 | 119/191<br>123/191 |
| [F08](graphs/v11.2/F08_dist.png) | Sweetening-agent | 11.1<br>11.2 | 2947<br>2988 | 26/56<br>27/56 |
| [F09](graphs/v11.2/F09_dist.png) | Fortification-agent | 11.1<br>11.2 | 9486<br>9508 | 45/51<br>46/51 |
| [F10](graphs/v11.2/F10_dist.png) | Qualitative-info | 11.1<br>11.2 | 52089<br>52281 | 70/81<br>70/81 |
| [F11](graphs/v11.2/F11_dist.png) | Alcohol-content | 11.1<br>11.2 | 467<br>473 | 36/191<br>38/191 |
| [F12](graphs/v11.2/F12_dist.png) | Dough-Mass | 11.1<br>11.2 | 282<br>282 | 12/33<br>12/33 |
| [F17](graphs/v11.2/F17_dist.png) | Extent-of-cooking | 11.1<br>11.2 | 12859<br>12861 | 14/15<br>14/14 |
| [F18](graphs/v11.2/F18_dist.png) | Packaging-format | 11.1<br>11.2 | 5914<br>5930 | 13/17<br>13/17 |
| [F19](graphs/v11.2/F19_dist.png) | Packaging-material | 11.1<br>11.2 | 28549<br>28678 | 25/34<br>25/34 |
| [F20](graphs/v11.2/F20_dist.png) | Part-consumed-analysed | 11.1<br>11.2 | 10963<br>11005 | 32/55<br>34/55 |
| [F21](graphs/v11.2/F21_dist.png) | Production-method | 11.1<br>11.2 | 6418<br>6457 | 11/23<br>12/23 |
| [F22](graphs/v11.2/F22_dist.png) | Preparation-production-place | 11.1<br>11.2 | 18662<br>18669 | 9/19<br>10/19 |
| [F23](graphs/v11.2/F23_dist.png) | Target-consumer | 11.1<br>11.2 | 16687<br>16756 | 13/63<br>13/63 |
| [F24](graphs/v11.2/F24_dist.png) | Intended-use | 11.1<br>11.2 | 2073<br>2075 | 8/11<br>8/11 |
| [F25](graphs/v11.2/F25_dist.png) | Risky-Ingredient | 11.1<br>11.2 | 1317<br>1317 | 2/6<br>2/6 |
| [F26](graphs/v11.2/F26_dist.png) | Generic-term | 11.1<br>11.2 | 17547<br>18030 | 2/2<br>2/2 |
| [F27](graphs/v11.2/F27_dist.png) | Source-commodities | 11.1<br>11.2 | 13707<br>13846 | 361/2482<br>400/2482 |
| [F28](graphs/v11.2/F28_dist.png) | Process | 11.1<br>11.2 | 118745<br>120053 | 130/196<br>133/196 |
| [F29](graphs/v11.2/F29_dist.png) | Purpose-of-raising | 11.1<br>11.2 | 0<br>0 | 0/22<br>0/22 |
| [F30](graphs/v11.2/F30_dist.png) | Reproductive-level | 11.1<br>11.2 | 0<br>0 | 0/4<br>0/4 |
| [F31](graphs/v11.2/F31_dist.png) | Animal-age-class | 11.1<br>11.2 | 957<br>1338 | 7/46<br>7/46 |
| [F32](graphs/v11.2/F32_dist.png) | Gender | 11.1<br>11.2 | 1091<br>1484 | 3/7<br>3/7 |
| [F33](graphs/v11.2/F33_dist.png) | Legislative-classes | 11.1<br>11.2 | 2710<br>2786 | 44/260<br>48/260 |

<p align="right">
   <a href="expo-models">Next</a>
</p>
<p align="right">
   <a href="expo">Previous</a>
</p>