![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

# Predict - Public API
This API returns a list of suggested FoodEx2 codes for the given food description and the specified model.
### Request type:
* **GET**
* **Content-type**: `application/json`

### Parameters
* **text**: text in English which describe the food to codify in FoodEx2
* **model**: model to query 
  * **BT** : query baseterm model,
  * **CAT**: query categories model,
  * **F`xy`**: query facets in category (`x` between [0,3] - `y` between [1,9]) 
* **threshold**: minimum percentage of accuracy (between [0,1]) each term has to have in order to be returned

<table>
<tr>
<td> Example </td> <td> Response </td>
</tr>
<tr>
<td> htttp://api_namespace/<br\>predict?<br\>text=chocolate+bar+with+hazelnuts&<br\>model=BT&<br\>threshold=0.8 </td>
<td>

```json
{
    "BT": {
        "A034R": {
            "termCode": "A034R",
            "termExtendedName": "Chocolate coated confectionery",
            "termScopeNote": "The group includes any type of Chocolate ...",
            "deprecated": 0,
            "scientificNames": null,
            "commonNames": null,
            "allFacets": "F02.A06EL$F04.A03HF$F04.A036N$F28.A07HP",
            "detailLevel": "C",
            "termType": "s",
            "acc": 0.4873897433280945
        },
        "A034Q": {
            "termCode": "A034Q",
            "termExtendedName": "Filled chocolate",
            "termScopeNote": "The group includes any type of Filled ...",
            "deprecated": 0,
            "scientificNames": null,
            "commonNames": "chocolate with nuts$chocolate with raisins",
            "allFacets": "F02.A06EL$F04.A03HF$F04.A036N",
            "detailLevel": "C",
            "termType": "s",
            "acc": 0.4801318943500519
        }
    }
}
```

</td>
</tr>
<tr>
<td> htttp://api_namespace/<br\>predict?<br\>text=chocolate+bar+with+hazelnuts&<br\>model=F04&<br\>threshold=0.25 </td>
<td>

```json
{
    "F04": {
        "A014L": {
            "termCode": "A014L",
            "termExtendedName": "Hazelnuts",
            "termScopeNote": "Tree nuts from the plant classified under ...",
            "deprecated": 0,
            "scientificNames": "Corylus avellana L.",
            "commonNames": "Cobnuts$Common hazelnut",
            "allFacets": "F01.A0CFH$F02.A066R$F27.A014L",
            "detailLevel": "E",
            "termType": "r",
            "acc": 0.9990226030349731
        },
        "A0C6P": {
            "termCode": "A0C6P",
            "termExtendedName": "Chocolate spread",
            "termScopeNote": "The group includes Spreadable chocolate ...",
            "deprecated": 0,
            "scientificNames": null,
            "commonNames": "nutella",
            "allFacets": "F02.A06EL$F04.A03HF$F04.A036N",
            "detailLevel": "C",
            "termType": "s",
            "acc": 0.438088595867157
        }
    }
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