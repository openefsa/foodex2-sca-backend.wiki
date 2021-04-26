![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

The FoodEx2 smart coding application is equipped with a series of machine learning models that can suggest a series of terms for each specific problem encountered on the FoodEx2 coding system. In particular, when coding in FoodEx2, three main problems are encounter as follows:
1. Find the base term,
2. Find the facet categories to enable,
3. Find facets for each enabled category.

For each model has been defined the base dataset, on which to train the model, and the problem or objective to solve. Below additional information related with the models released:

* Machine Learning Framework: Spacy
* Model architecture: Simple CNN

| name | textcat type | train/val split | version | date of<br>publication | epochs | score | top-10 accuracy* | test accuracy** |
| :--- | :---: | :---: | :---: | :---: | :---: |:---: |:---: | :---: |
| BT | single-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 80%<br>77% | 95.23%<br>95.14% | N/A | 
| CAT |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 71%<br>71% | 76.51%<br>76.44% | N/A |
| F01 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |21<br>16 | 41%<br>34% | 58.67%<br>58.43% | N/A |
| F02 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |19<br>30 | 58%<br>52% | 90.58%<br>89.17% | N/A |
| F03 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |28<br>30 | 85%<br>87% | 93.16%<br>92.84% | N/A |
| F04 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 58%<br>56% | 51.52%<br>51.47% | N/A |
| F06 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |21<br>21 | 67%<br>67% | 89.78%<br>86.63% | N/A |
| F07 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |27<br>27 | 57%<br>57% | 75.37%<br>73.78% | N/A |
| F08 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 54%<br>63% | 91.46%<br>93.78% | N/A |
| F09 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |27<br>27 | 65%<br>65% | 66.32%<br>66.9% | N/A |
| F10 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 70%<br>73% | 88.88%<br>89.47% | N/A |
| F11 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |1<br>1 | 28%<br>25% | 16.60%<br>9.58% | N/A |
| F12 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |1<br>1 | 24%<br>35% | 37.24%<br>35.86% | N/A |
| F17 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 84%<br>77% | 91.24%<br>90.82% | N/A |
| F18 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 94%<br>91% | 98.31%<br>97.47% | N/A |
| F19 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>29 | 76%<br>71% | 96.06%<br>95.41% | N/A |
| F20 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |27<br>27 | 59%<br>50% | 93.31%<br>90.48% | N/A |
| F21 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |22<br>22 | 65%<br>78% | 95.95%<br>97.06% | N/A |
| F22 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |29<br>29 | 83%<br>76% | 97.46%<br>97.35% | N/A |
| F23 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |24<br>24 | 87%<br>84% | 99.46%<br>99.3% | N/A |
| F24 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 97%<br>90% | 99.52%<br>99.52% | N/A |
| F25 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |18<br>18 | 100%<br>100% | 100%<br>100% | N/A |
| F26 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 99%<br>99% | 99.64%<br>99.60% | N/A |
| F27 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |29<br>29 | 49%<br>47% | 71.51%<br>70.82% | N/A |
| F28 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>30 | 72%<br>71% | 80.96%<br>81.81% | N/A |
| F29 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |N/A | N/A | N/A | N/A |
| F30 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |N/A | N/A | N/A | N/A |
| F31 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |30<br>22 | 98%<br>95% | 98.54%<br>98.81% | N/A |
| F32 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |28<br>21 | 100%<br>99% | 100%<br>99.73% | N/A |
| F33 |  multi-label | 0.9/0.1 | 11.1<br>11.2 | 19-04-2021<br>26-04-2021 |18<br>17 | 52%<br>60% | 79.93%<br>85.3% | N/A |

_* **top-10 accuracy** refers to the accuracy value returned by a custom evaluation which attribute a score based on the position of the gold value among the top 10 predictions returned by the model. This value is currently calculated using the validation dataset._

_* **test accuracy** cannot be evaluated as there is not a valid rapresentative dataset for the all list of classes found in the exposure hierarchy._

<p align="right">
   <a href="apis">Next</a>
</p>
<p align="right">
   <a href="expo-data">Previous</a>
</p>