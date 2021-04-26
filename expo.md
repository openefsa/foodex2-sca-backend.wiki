![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

Each model has been trained with data coming from the EFSA's data werehouse (containing all the data submitted by the data providers during repoting period). This section explains the procedures used to create the dataset used to train the models.

The original dataset is composed of different records coming from the EFSA's Data Warehouse. More specifically the consumtpion, EU menu and food data have been extracted. In addition, only food terms that can be reported on the _"reporting"_ and _"exposure"_ hierearchies have been kept, leaving out all feed data or other records which are currently labeled as _"deprecated"_ on **FoodEx2 MTX (Matrix catalogue 12.0**. 

**_For additional information on this catalogue check the following [link](https://www.efsa.europa.eu/en/data/data-standardisation). Please note that the catalogue will be updated only when re-training the models._**

EFSA's plan is to update the original dataset whenever new large amounts of data are submitted that could improve model's accuracy (refer to the models section for more information).

<p align="right">
   <a href="expo-data">Next</a>
</p>
<p align="right">
   <a href="domains">Previous</a>
</p>