![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

The facet models have the task of suggesting facets starting from the free text given in input and the chosen facet category.

## Data
### records for each facet category
<p align="center">
    <img src="graphs/records.svg" alt="Image"/>
</p>

### unique labels for each facet category
<p align="center">
    <img src="graphs/labels.svg" alt="Image"/>
</p>

## Model details
* Date of training (yyyy-mm-dd): 2020-09-10;
* Model verion: 5;
* Type of model: SpaCy CNN multi text classifier;
* Number of epochs: 10;
* Train test split: 0.9.

### accuracy for each category
| Facet Category     | Accuracy (%) | Precision (%) | Recall (%) | F-score (%) |
| ------------------ | ------------ | ------------- | ---------- | ----------- |
| F01      | 99.6       | 81.4      | 45.3       | 45.3       |
| F02      | 99.7       | 86.1      | 86.1       | 86.1       |
| F03      | 98.9       | 96.0      | 79.9       | 79.9       |
| F04      | 99.9       | 95.4      | 56.1       | 56.1       |
| F06      | 94.9       | 94.4      | 74.5       | 74.5       |
| F07      | 99.6       | 97.2      | 64.3       | 64.3       |
| F08      | 99.6       | 96.2      | 91.8       | 91.8       |
| F09      | 99.7       | 86.1      | 81.9       | 81.9       |
| F10      | 99.7       | 93.6      | 86.6       | 86.6       |
| F11      | 98.1       | /      | /       | /       |
| F12      | 99.4       | 100       | 92.0       | 92.0       |
| F17      | 99.7       | 99.5      | 97.8       | 97.8       |
| F18      | 99.0       | 98.6      | 88.2       | 88.2       |
| F19      | 99.3       | 96.1      | 89.2       | 89.2       |
| F20      | 99.2       | 90.3      | 86.3       | 86.3       |
| F21      | 98.5       | 95.2      | 90.8       | 90.8       |
| F22      | 97.7       | 90.3      | 81.6       | 81.6       |
| F23      | 97.6       | 98.3      | 74.4       | 74.4       |
| F24      | 99.8       | 99.7      | 98.7       | 98.7       |
| F25      | 100        | 100       | 100        | 100        |
| F26      | 96.4       | 96.5      | 96.3       | 96.3       |
| F27      | 99.9       | 94.9      | 72.3       | 72.3       |
| F28      | 99.6       | 92.9      | 70.4       | 70.4       |
| F31      | 100        | 100       | 100        | 100        |
| F32      | 100        | 100       | 100        | 100        |
| F33      | 98.5       | 100       | 64.7       | 64.7       |



<p align="right">
   <a href="Official-guideline">Next</a>
</p>
<p align="right">
   <a href="Facet-categories">Previous</a>
</p>