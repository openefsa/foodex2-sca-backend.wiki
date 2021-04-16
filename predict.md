![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

# Predict - Public API
This API allows to obtain a series of FoodEx2 suggestions on a specific model required.

### Request type:
* **GET**
* **Content-type**: `application/json`

### Parameters
* **desc**: description of the food to be coded in FoodEx2
* **threshold**: minimum accuracy (float value between [0,1]) required for each predicted term
* **lang**: language used for describing the food (this will automatically be translated to english)
* **model**: machine learning model to query. The available ones are:
  * **BT** : base term model
  * **CAT**: facet categories model
  * **F`xy`**: facets in category (`x` between [0,3] - `y` between [1,9])


<table>
<tr>
<td> Example </td> <td> Response </td>
</tr>
<tr>
<td> http://api_namespace/<br>predict?<br>desc=yogurt%20con%20fragole<br>&thld=0.5<br>&lang=it<br>&model=BT </td>
<td>

```json
{
    "desc": {
        "orig": "yogurt con fragole",
        "trsl": "yogurt with strawberries"
    },
    "BT": [{
            "termCode": "A02NH",
            "termExtendedName": "Yoghurt, cow milk, flavoured",
            "termScopeNote": "The group includes any...",
            "deprecated": 0,
            "allFacets": "A02NH#F02.A0BZ2$F27.A04HG$F28.A0CQZ",
            "detailLevel": "E",
            "termType": "d",
            "acc": 0.591014564037323
        }
    ]
}
```

</td>
</tr>
<tr>
<td> htttp://api_namespace/<br>predict?<br>desc=yogurt%20con%20fragole<br>&thld=0.5<br>&lang=it<br>&model=F04 </td>
<td>

```json
{
    "desc": {
        "orig": "yogurt con fragole",
        "trsl": "yogurt with strawberries"
    },
    "F04": [{
            "termCode": "A01EA",
            "termExtendedName": "Strawberries",
            "termScopeNote": "Berries or small fruits...",
            "deprecated": 0,
            "allFacets": "A01EA#F01.A05YV$F02.A0ELC$F27.A01EA",
            "detailLevel": "E",
            "termType": "r",
            "acc": 0.8980035185813904
        }
    ]
}

```

</td>
</tr>
</table>


<p align="right">
   <a href="predict_all">Next</a>
</p>
<p align="right">
   <a href="rest-apis">Previous</a>
</p>