![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

# Predict_all - Public API
This API returns a list of suggested FoodEx2 codes for the given food description.

### Request type:
* **GET**
* **Content-type**: `application/json`

### Parameters
* **text**: text in English which describe the food to codify in FoodEx2
* **threshold**: minimum percentage of accuracy (between [0,1]) each term has to have in order to be returned

<table>
<tr>
<td> Example </td> <td> Response </td>
</tr>
<tr>
<td> htttp://api_namespace/<br\>predict_all?<br\>text=chocolate+bar+with+hazelnuts&<br\>threshold=0.8 </td>
<td>

```json
{
    "BT": {},
    "CAT": {
        "F04": {
            "code": "F04",
            "name": "ingred",
            "label": "Ingredient",
            "scopeNote": "This facet collects ingredients ...",
            "attributeReportable": "O",
            "attributeSingleOrRepeatable": "repeatable",
            "deprecated": 0,
            "acc": 0.8728139400482178,
            "facets": {
                "A014L": {
                    "termCode": "A014L",
                    "termExtendedName": "Hazelnuts",
                    "termScopeNote": "Tree nuts from the plant ...",
                    "deprecated": 0,
                    "scientificNames": "Corylus avellana L.",
                    "commonNames": "Cobnuts$Common hazelnut",
                    "allFacets": "F01.A0CFH$F02.A066R$F27.A014L",
                    "detailLevel": "E",
                    "termType": "r",
                    "acc": 0.9990226030349731
                }
            }
        }
    }
}

```

</td>
</tr>
</table>


<p align="right">
   <a href="post_feedback">Next</a>
</p>
<p align="right">
   <a href="predict">Previous</a>
</p>