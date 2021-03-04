![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

# Predict - Public API
This API allows to obtain a series of FoodEx2 suggestions on a specific model required.

### Request type:
* **GET**
* **Content-type**: `application/json`

### Parameters
* **text**: description of the food to be coded in FoodEx2 (currently only English is accepted)
* **model**: machine learning model to query. It is possible to select one of the following models:
  * **BT** : base term model
  * **CAT**: facet categories model
  * **F`xy`**: facets in category (`x` between [0,3] - `y` between [1,9])
* **threshold**: minimum accuracy (float value between [0,1]) that each suggested term must have

<table>
<tr>
<td> Example </td> <td> Response </td>
</tr>
<tr>
<td> htttp://api_namespace/<br\>predict?<br\>text=chocolate+bar+with+hazelnuts&<br\>model=BT&<br\>threshold=0.8 </td>
<td>

```json
{
    "bt": {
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