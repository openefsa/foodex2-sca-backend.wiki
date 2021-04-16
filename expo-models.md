![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

The FoodEx2 smart coding application is equipped with a series of machine learning models that can suggest a series of terms for each specific problem encountered on the FoodEx2 coding system. In particular, when coding in FoodEx2, three main problems are encounter as follows:
1. Find the base term,
2. Find the facet categories to enable,
3. Find facets for each enabled category.

For each model has been defined the base dataset, on which to train the model, and the problem or objective to solve.

# Models
* Creation Date: 28-03-2021
* Publication Date: 19-04-2021
* Machine Learning Framework: Spacy
* Model architecture: Simple CNN

| name | version | textcat type | epochs | train/val split | score | top-10 accuracy* | test accuracy** |
| :--- | :---: | :---: | :---: | :---: | :---: |:---: |:---: |
| BT | v11.2 | single-label | 30 | 0.9/0.1 | 80% | 95.23% | N/A | 
| CAT | v11.2 | multi-label | 30 | 0.9/0.1 | 71% | 76.51% | N/A |
| F01 | v11.2 | multi-label | 21 | 0.9/0.1 | 41% | 58.67% | N/A |
| F02 | v11.2 | multi-label | 19 | 0.9/0.1 | 58% | 90.58% | N/A |
| F03 | v11.2 | multi-label | 28 | 0.9/0.1 | 85% | 93.16% | N/A |
| F04 | v11.2 | multi-label | 30 | 0.9/0.1 | 58% | 51.52% | N/A |
| F06 | v11.2 | multi-label | 21 | 0.9/0.1 | 67% | 89.78% | N/A |
| F07 | v11.2 | multi-label | 27 | 0.9/0.1 | 57% | 75.37% | N/A |
| F08 | v11.2 | multi-label | 30 | 0.9/0.1 | 54% | 91.46% | N/A |
| F09 | v11.2 | multi-label | 27 | 0.9/0.1 | 65% | 66.32% | N/A |
| F10 | v11.2 | multi-label | 30 | 0.9/0.1 | 70% | 88.88% | N/A |
| F11 | v11.2 | multi-label | 1 | 0.9/0.1 | 28% | 16.60% | N/A |
| F12 | v11.2 | multi-label | 1 | 0.9/0.1 | 24% | 37.24% | N/A |
| F17 | v11.2 | multi-label | 30 | 0.9/0.1 | 84% | 91.24% | N/A |
| F18 | v11.2 | multi-label | 30 | 0.9/0.1 | 94% | 98.31% | N/A |
| F19 | v11.2 | multi-label | 30 | 0.9/0.1 | 76% | 96.06% | N/A |
| F20 | v11.2 | multi-label | 27 | 0.9/0.1 | 59% | 93.31% | N/A |
| F21 | v11.2 | multi-label | 22 | 0.9/0.1 | 65% | 95.95% | N/A |
| F22 | v11.2 | multi-label | 29 | 0.9/0.1 | 83% | 97.46% | N/A |
| F23 | v11.2 | multi-label | 24 | 0.9/0.1 | 87% | 99.46% | N/A |
| F24 | v11.2 | multi-label | 30 | 0.9/0.1 | 97% | 99.52% | N/A |
| F24 | v11.2 | multi-label | 30 | 0.9/0.1 | 97% | 99.52% | N/A |
| F25 | v11.2 | multi-label | 18 | 0.9/0.1 | 100% | 100.52% | N/A |
| F26 | v11.2 | multi-label | 30 | 0.9/0.1 | 99% | 99.64% | N/A |
| F27 | v11.2 | multi-label | 29 | 0.9/0.1 | 49% | 71.51% | N/A |
| F28 | v11.2 | multi-label | 30 | 0.9/0.1 | 72% | 80.96% | N/A |
| F29 | v11.2 | multi-label | N/A | 0.9/0.1 | N/A | N/A | N/A |
| F30 | v11.2 | multi-label | N/A | 0.9/0.1 | N/A | N/A | N/A |
| F31 | v11.2 | multi-label | 30 | 0.9/0.1 | 98% | 98.54% | N/A |
| F32 | v11.2 | multi-label | 28 | 0.9/0.1 | 100% | 100% | N/A |
| F33 | v11.2 | multi-label | 18 | 0.9/0.1 | 52% | 79.93% | N/A |

_* **top-10 accuracy** refers to the accuracy value returned by a custom evaluation which attribute a score based on the position of the gold value among the top 10 predictions returned by the model. This value is currently calculated using the validation dataset._

_* **test accuracy** cannot be evaluated as there is not a valid rapresentative dataset for the all list of classes found in the exposure hierarchy._

<p align="right">
   <a href="apis">Next</a>
</p>
<p align="right">
   <a href="expo-data">Previous</a>
</p>