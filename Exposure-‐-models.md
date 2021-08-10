![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

The FoodEx2 smart coding application is equipped with a series of machine learning models that can suggest terms for each specific problem encountered during the coding in FoodEx2. In particular, three main problems are encounter as follows:
1. Find the base term,
2. Find the facet categories to enable,
3. Find facets for each enabled category.

For each model has been defined the base dataset, on which to train the model, and the problem or objective to solve. Below additional information related with the models released:

* **Machine Learning Framework**: Spacy
* **Model architecture**: Simple CNN

| name | textcat type | train/val split | version | date of<br>publication | epochs | val score | top-3 test accuracy* |
| :--- | :---: | :---: | :---: | :---: | :---: |:---: |:---: |
| BT | single-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>30<br>30 | 80%<br>77%<br>78%<br>89% | 77.98%<br>78.30%<br>87.82%<br>93.30% | 
| CAT |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>30<br>30 | 71%<br>71%<br>74%<br>76% | 46.97%<br>48.19%<br>52.29%<br>57.11% |
| F01 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 21<br>16<br>24<br>16 | 41%<br>34%<br>40%<br>64% | 22.77%<br>16.64%<br>32.41%<br>56.50% |
| F02 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 19<br>30<br>20<br>19 | 58%<br>52%<br>51%<br>79% | 53.97%<br>50.72%<br>67.72%<br>86.39% |
| F03 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 28<br>30<br>30<br>28 | 85%<br>87%<br>88%<br>87% | 58.05%<br>62.15%<br>63.80%<br>73.87% |
| F04 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>30<br>30 | 58%<br>56%<br>57%<br>60% | 30.57%<br>30.57%<br>32.32%<br>36.41% |
| F06 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 21<br>21<br>23<br>18 | 67%<br>67%<br>69%<br>75% | 60.28%<br>61.23%<br>67.75%<br>77.86% |
| F07 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 27<br>27<br>27<br>19 | 57%<br>57%<br>61%<br>65% | 53.97%<br>51.53%<br>57.93%<br>69.77% |
| F08 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>27<br>25 | 54%<br>63%<br>63%<br>68% | 45.61%<br>48.50%<br>51.54%<br>76.51% |
| F09 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 27<br>27<br>26<br>21 | 65%<br>65%<br>64%<br>68% | 46.00%<br>46.14%<br>47.83%<br>56.23% |
| F10 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>29<br>29 | 70%<br>73%<br>73%<br>72% | 70.30%<br>70.21%<br>71.57%<br>76.70% |
| F11 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 1<br>1<br>27<br>1 | 28%<br>25%<br>64%<br>29% | 4.42%<br>11.24%<br>60.64%<br>7.63% |
| F12 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 1<br>1<br>30<br>1 | 24%<br>35%<br>84% | 17.36%<br>31.94%<br>91.67%<br>34.72% |
| F17 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>30<br>16 | 84%<br>77%<br>69% | 39.17%<br>38.63%<br>40.03%<br>64.37% |
| F18 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>28<br>26 | 94%<br>91%<br>88% | 53.54%<br>53.39%<br>58.50%<br>81.18% |
| F19 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>29<br>29<br>30 | 76%<br>71%<br>87% | 59.19%<br>60.39%<br>64.13%<br>74.04% |
| F20 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 27<br>27<br>23<br>29 | 59%<br>50%<br>60% | 50.94%<br>47.92%<br>58.23%<br>79.21% |
| F21 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 22<br>22<br>30<br>28 | 65%<br>78%<br>72% | 52.24%<br>49.81%<br>71.64%<br>92.46% |
| F22 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 29<br>29<br>30<br>26 | 83%<br>76%<br>66% | 49.70%<br>51.58%<br>53.00%<br>61.17% |
| F23 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 24<br>24<br>29<br>25 | 87%<br>84%<br>79% | 94.60%<br>94.87%<br>97.12%<br>98.93% |
| F24 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>29<br>28 | 97%<br>90%<br>92% | 87.89%<br>83.24%<br>98.41%<br>99.38% |
| F25 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 18<br>18<br>18<br>23 | 100%<br>100%<br>100% | 96.20%<br>95.32%<br>96.20%<br>99.12% |
| F26 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>30<br>28 | 99%<br>99%<br>99% | 89.56%<br>88.87%<br>95.42%<br>96.15% |
| F27 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 29<br>29<br>27<br>24 | 49%<br>47%<br>51% | 50.52%<br>50.09%<br>57.84%<br>59.66% |
| F28 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>30<br>30<br>30 | 72%<br>71%<br>72% | 36.62%<br>37.14%<br>43.87%<br>51.62% |
| F29 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | n.a.<br>n.a.<br>1<br>1 | n.a.<br>n.a.<br>52% | n.a.<br>n.a.<br>86.67%<br>100.0% |
| F30 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | n.a.<br>n.a.<br>1<br>1 | n.a.<br>n.a.<br>94% | n.a.<br>n.a.<br>66.67%<br>75.00% |
| F31 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 30<br>22<br>21<br>22 | 98%<br>95%<br>75% | 61.98%<br>59.38%<br>89.84%<br>97.14% |
| F32 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 28<br>21<br>16<br>17 | 100%<br>99% <br>82% | 92.42%<br>93.27%<br>99.66%<br>99.83% |
| F33 |  multi-label | 0.9/0.1<br>0.9/0.1<br>0.9/0.1<br>0.85/0.15| 11.1.0<br>11.2.0<br>11.3.0<br>11.3.1 | 19-04-2021<br>26-04-2021<br>16-06-2021<br>? | 18<br>17<br>30<br>25 | 52%<br>60%<br>64% | 21.96%<br>23.70%<br>79.32%<br>90.01% |

_* **top-3 test accuracy** refers to the accuracy value returned by a custom evaluation which attribute a score based on the position of the gold value among the top 3 predictions returned by the model. This value is currently calculated using a non rapresentative test dataset (not all list of classes have examples)._

<p align="right">
   <a href="apis">Next</a>
</p>
<p align="right">
   <a href="Exposure-‐-data">Previous</a>
</p>