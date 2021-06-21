![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

FoodEx2 SCA v1.4 or above, is capable of generating FoodEx2 codes for terms that are available under the _reporting_ **and** _exposure_ hierarchies found in the **FoodEx2 MTX (Matrix catalogue) v12.0**.

**_For additional information on this catalogue check the following [link](https://www.efsa.europa.eu/en/data/data-standardisation)._**

In order to do so, we trained various machine learning models using data from the EFSA Data Warehouse (containing data submitted by data providers during reporting periods). More specifically, we retained only records available in the _Comprehensive database_ for which the FoodEx2 code appears in the hierarchies mentioned above. 

EFSA's plan is to update the original dataset whenever new large amounts of data are submitted that could possibly improve the accuracy of the model (check [expo-models](expo-models)).

Additional information about the data used and the model metrics will be presented in the next sections.

<p align="right">
   <a href="Exposure---models">Next</a>
</p>
<p align="right">
   <a href="foodex2-domains">Previous</a>
</p>