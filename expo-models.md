![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

The FoodEx2 smart coding application is equipped with a series of machine learning models that can suggest a series of terms for each specific problem encountered on the FoodEx2 coding system. In particular, when coding in FoodEx2, three main problems are encounter as follows:
1. Find the base term,
2. Find the facet categories to enable,
3. Find facets for each enabled category.

For each model has been defined the base dataset, on which to train the model, and the problem or objective to solve. Below additional information related with the models released:

* Machine Learning Framework: Spacy
* Model architecture: Simple CNN

| name | textcat type | train/val split | version | date of<br>publication | epochs | val score | top-3 test accuracy* |
| :--- | :---: | :---: | :---: | :---: | :---: |:---: |:---: |
| BT | single-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>30 | 80%<br>77%<br>78% | 76.42%<br>76.66%<br>91.06% | 
| CAT |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>30 | 71%<br>71%<br>74% | 51.32%<br>52.27%<br>59.34% |
| F01 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 21<br>16<br>24 | 41%<br>34%<br>40% | 33.46%<br>28.24%<br>48.48% |
| F02 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 19<br>30<br>20 | 58%<br>52%<br>51% | 67.53%<br>65.46%<br>78.16% |
| F03 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 28<br>30<br>30 | 85%<br>87%<br>88% | 79.03%<br>81.08%<br>89.34% |
| F04 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>30 | 58%<br>56%<br>57% | 39.27%<br>39.34%<br>43.61% |
| F06 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 21<br>21<br>23 | 67%<br>67%<br>69% | 60.30%<br>60.39%<br>80.15% |
| F07 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 27<br>27<br>27 | 57%<br>57%<br>61% | 60.56%<br>58.60%<br>67.71% |
| F08 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>27 | 54%<br>63%<br>63% | 76.89%<br>79.74%<br>88.48% |
| F09 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 27<br>27<br>26 | 65%<br>65%<br>64% | 57.82%<br>58.39%<br>61.92% |
| F10 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>29 | 70%<br>73%<br>73% | 71.50%<br>71.91%<br>79.48% |
| F11 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 1<br>1<br>27 | 28%<br>25%<br>64% | 4.98%<br>7.66%<br>62.07% |
| F12 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 1<br>1<br>30 | 24%<br>35%<br>84% | 25.17%<br>15.65%<br>97.96% |
| F17 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>30 | 84%<br>77%<br>69% | 41.52%<br>41.77%<br>58.63% |
| F18 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>28 | 94%<br>91%<br>88% | 78.32%<br>78.15%<br>97.33% |
| F19 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>29<br>29 | 76%<br>71%<br>87% | 79.58%<br>81.27%<br>92.78% |
| F20 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 27<br>27<br>23 | 59%<br>50%<br>60% | 66.6%<br>64.71%<br>85.64% |
| F21 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 22<br>22<br>30 | 65%<br>78%<br>72% | 64.18%<br>61.87%<br>96.42% |
| F22 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 29<br>29<br>30 | 83%<br>76%<br>66% | 78.73%<br>80.13%<br>91.99% |
| F23 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 24<br>24<br>29 | 87%<br>84%<br>79% | 97.10%<br>96.75%<br>98.94% |
| F24 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>29 | 97%<br>90%<br>92% | 90.00%<br>86.12%<br>99.04% |
| F25 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 18<br>18<br>18 | 100%<br>100%<br>100% | 99.07%<br>98.77%<br>99.07% |
| F26 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>30 | 99%<br>99%<br>99% | 91.33%<br>90.33%<br>99.28% |
| F27 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 29<br>29<br>27 | 49%<br>47%<br>51% | 54.20%<br>53.56%<br>62.82% |
| F28 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>30<br>30 | 72%<br>71%<br>73% | 52.71%<br>53.31%<br>70.15% |
| F29 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | n.a.<br>n.a.<br>1 | n.a.<br>n.a.<br>52% | n.a.<br>n.a.<br>93.33% |
| F30 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | n.a.<br>n.a.<br>1 | n.a.<br>n.a.<br>94% | n.a.<br>n.a.<br>93.33% |
| F31 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 30<br>22<br>21 | 98%<br>95%<br>75% | 67.92%<br>65.21%<br>93.33% |
| F32 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 28<br>21<br>16 | 100%<br>99% <br>82% | 91.50%<br>91.63%<br>99.87% |
| F33 |  multi-label | 0.9/0.1 | 11.1<br>11.2<br>11.3 | 19-04-2021<br>26-04-2021<br>16-06-2021 | 18<br>17<br>30 | 52%<br>60%<br>64% | 21.30%<br>23.98%<br>82.46% |

_* **top-3 test accuracy** refers to the accuracy value returned by a custom evaluation which attribute a score based on the position of the gold value among the top 3 predictions returned by the model. This value is currently calculated using a non rapresentative test dataset (not all list of classes have examples)._

<p align="right">
   <a href="apis">Next</a>
</p>
<p align="right">
   <a href="expo-data">Previous</a>
</p>