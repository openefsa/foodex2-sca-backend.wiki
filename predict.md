# Predict
This API returns a list of suggested FoodEx2 codes for the given food description and the specified model.

### Parameters
* **text**: text in English which describe the food to codify in FoodEx2
* **model**: model to query 
  * **BT** : query baseterm model,
  * **CAT**: query categories model,
  * **F_xy_**: query facets in category (x between [0,3] - y between [1,9])
* **threshold**: minimum percentage of accuracy (between [0,1]) each term has to have in order to be returned

Examples:
htttp://api_namespace/predict?text="chocolate%20bar%20with%20hazelnuts"&model="BT"&threshold=0.8

htttp://api_namespace/predict?text="chocolate%20bar%20with%20hazelnuts"&model="F04"&threshold=0.25