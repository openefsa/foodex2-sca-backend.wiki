![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

This page describes the data used for training the FoodEx2 Exposure models.

### Training dataset
Once the source dataset is constructed, various Natural Language Processing (NLP) functions are applied to each record. The list below shows the most important methods applied:
* Normalization and lower case,
* Verify the correctness of the FoodEx2 codes (simple and compound),
* Clean special characters and punctuation unnecessary for the analysis,
* Remove duplicate words,
* Remove custom sentences (e.g. sentences introduced by data collection tools),
* Remove custom stop words,
* Word lemmatization (remove tense and plural forms).

Once the original dataset has been cleaned all duplicate records are removed. This is the final training dataset used for training the various models. The following table summarise information about the training dataset:
* **version** : training dataset and models version,
* **foodEx2 domain** : FoodEx2 hierarchies to which the collected data belong,
* **original features** : number of FoodEx2 records extracted from DWH,
* **cleaned features** : number of FoodEx2 records after appling NLP functions listed above. 

| version | foodex2 domain | original features | cleaned features |
| :--- | :---: | :---: | :---: |
| v.11.1.0 | exposure | n.a. | n.a. |
| v.11.2.0 | exposure | 374410 | 302265 |
| v.11.3.0 | exposure | 416290 | 388371 |
| v.11.3.1 | exposure | 510736 | 464175 |

### Training dataset per model
The following table summarise information about the training dataset for each model:
* **name** : model's name,
* **version** : version of the training data and model,
* **training features** : number of records used for training the model,
* **classes** : number of FoodEx2 terms (also called classes) covered in the domain model (the total number of terms is extracted from latest catalogue version where the reportable flag is set to 1). 

_Click on the short name link to see the plot of the data distribution for that specific model._

| short name | name | version | training features | covered classes | total classes |
| :--- | :--- |:--- | :---: | :---: | :---: |
| [BT](graphs/v11.3.1/BT_dist.png) | Base term | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 222329<br>223481<br>284882<br>219355 | 2325<br>2468<br>2664<br>2584 | 4367 |
| [CAT](graphs/v11.3.1/CAT_dist.png) | Facet category | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 348286<br>352738<br>451196<br>352054 | 26<br>28<br>28<br>28 | 28 |
| [F01](graphs/v11.3.1/F01_dist.png) | Source | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 1796<br>2417<br>2832<br>2058 | 172<br>209<br>280<br>234 | 19744 |
| [F02](graphs/v11.3.1/F02_dist.png) | Part-nature | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 3056<br>3600<br>3323<br>1711 | 57<br>69<br>90<br>73 | 513 |
| [F03](graphs/v11.3.1/F03_dist.png) | Physical-state | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 23915<br>24126<br>27088<br>22024 | 22<br>22<br>22<br>23 | 30 |
| [F04](graphs/v11.3.1/F04_dist.png) | Ingredient | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 116082<br>116795<br>131954<br>111826 | 1432<br>1520<br>1623<br>1682 | 4496 |
| [F06](graphs/v11.3.1/F06_dist.png) | Surrounding-medium | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 4144<br>4151<br>5361<br>4000 | 25<br>25<br>26<br>27 | 27 |
| [F07](graphs/v11.3.1/F07_dist.png) | Fat-content | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 6436<br>6454<br>6721<br>6203 | 119<br>123<br>127<br>138 | 191 |
| [F08](graphs/v11.3.1/F08_dist.png) | Sweetening-agent | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 2947<br>2988<br>3841<br>4833 | 26<br>27<br>30<br>42 | 56 |
| [F09](graphs/v11.3.1/F09_dist.png) | Fortification-agent | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 9486<br>9508<br>10176<br>9187 | 45<br>46<br>46<br>47 | 51 |
| [F10](graphs/v11.3.1/F10_dist.png) | Qualitative-info | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 52089<br>52281<br>59313<br>44618 | 70<br>70<br>72<br>74 | 81 |
| [F11](graphs/v11.3.1/F11_dist.png) | Alcohol-content | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 467<br>473<br>520<br>313 | 36<br>38<br>42<br>34 | 191 |
| [F12](graphs/v11.3.1/F12_dist.png) | Dough-Mass | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 282<br>282<br>330<br>231 | 12<br>12<br>14<br>14 | 33 |
| [F17](graphs/v11.3.1/F17_dist.png) | Extent-of-cooking | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 12859<br>12861<br>12736<br>3097 | 14<br>14<br>14<br>15 | 15 |
| [F18](graphs/v11.3.1/F18_dist.png) | Packaging-format | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 5914<br>5930<br>9422<br>13355 | 13<br>13<br>14<br>17 | 17 |
| [F19](graphs/v11.3.1/F19_dist.png) | Packaging-material | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 28549<br>28678<br>46536<br>49383 | 25<br>25<br>28<br>29 | 34 |
| [F20](graphs/v11.3.1/F20_dist.png) | Part-consumed-analysed | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 10963<br>11005<br>12149<br>7367 | 32<br>34<br>38<br>38 | 55 |
| [F21](graphs/v11.3.1/F21_dist.png) | Production-method | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 6418<br>6457<br>22305<br>20426 | 11<br>12<br>17<br>20 | 23 |
| [F22](graphs/v11.3.1/F22_dist.png) | Preparation-production-place | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 18662<br>18669<br>22204<br>21333 | 9<br>10<br>11<br>17 | 19 |
| [F23](graphs/v11.3.1/F23_dist.png) | Target-consumer | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 16687<br>16756<br>19595<br>17776 | 13<br>13<br>15<br>15 | 63 |
| [F24](graphs/v11.3.1/F24_dist.png) | Intended-use | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 2073<br>2075<br>5392<br>3260 | 8<br>8<br>8<br>8 | 11 |
| [F25](graphs/v11.3.1/F25_dist.png) | Risky-Ingredient | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 1317<br>1317<br>1398<br>1074 | 2<br>2<br>2<br>3 | 6 |
| [F26](graphs/v11.3.1/F26_dist.png) | Generic-term | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 17547<br>18030<br>25868<br>19900 | 2<br>2<br>2<br>2 | 2 |
| [F27](graphs/v11.3.1/F27_dist.png) | Source-commodities | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 13707<br>13846<br>17182<br>12605 | 361<br>400<br>479<br>462 | 2482 |
| [F28](graphs/v11.3.1/F28_dist.png) | Process | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 118745<br>120053<br>143254<br>137889 | 130<br>133<br>149<br>162 | 196 |
| [F29](graphs/v11.3.1/F29_dist.png) | Purpose-of-raising | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 0<br>0<br>34<br>23 | 0<br>0<br>4<br>4 | 22 |
| [F30](graphs/v11.3.1/F30_dist.png) | Reproductive-level | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 0<br>0<br>11<br>11 | 0<br>0<br>2<br>2 | 4 |
| [F31](graphs/v11.3.1/F31_dist.png) | Animal-age-class | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 957<br>1338<br>1339<br>1219 | 7<br>7<br>10<br>10 | 46 |
| [F32](graphs/v11.3.1/F32_dist.png) | Gender | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 1091<br>1484<br>1789<br>1653 | 3<br>3<br>5<br>5 | 7 |
| [F33](graphs/v11.3.1/F33_dist.png) | Legislative-classes | 11.1.0<br>11.2.0<br>11.3.0 (online)<br>11.3.1 | 2710<br>2786<br>8869<br>7405 | 44<br>48<br>128<br>126 | 260 |

<p align="right">
   <a href="Exposure-‐-models">Next</a>
</p>
<p align="right">
   <a href="exposure">Previous</a>
</p>