![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

# Predict_all - Public API
This API returns a list of suggested FoodEx2 codes for each available model.

### Request type:
* **GET**
* **Content-type**: `application/json`

### Parameters
* **text**: description of the food to be coded in FoodEx2 (currently only English is accepted)
* **threshold**: minimum accuracy (float value between [0,1]) that each suggested term must have

<table>
<tr>
<td> Example </td> <td> Response </td>
</tr>
<tr>
<td> htttp://api_namespace/<br\>predict_all?<br\>text=chocolate+bar+with+hazelnuts&<br\>threshold=0.8 </td>
<td>

```json
{
    "bt": {
        "A02NH": {
            "termCode": "A02NH",
            "termExtendedName": "Yoghurt, cow milk, flavoured",
            "termScopeNote": "The group includes any type of flavoured Yoghurt made from cow milk. Flavouring may be considered minor ingredient. The part consumed/analysed is by default the whole or a portion of it representing the observed heterogeneity.\u00a3https://en.wikipedia.org/wiki/Yogurt\u00a3https://www.google.co.uk/search?tbm=isch&q=Yoghurt, cow milk, flavoured",
            "deprecated": 0,
            "scientificNames": null,
            "commonNames": null,
            "allFacets": "F02.A0BZ2$F27.A04HG$F28.A0CQZ",
            "detailLevel": "E",
            "termType": "d",
            "acc": 0.8717693090438843
        }
    },
    "cat": {
        "F04": {
            "code": "F04",
            "name": "ingred",
            "label": "Ingredient",
            "scopeNote": "This facet collects ingredients...",
            "attributeReportable": "O",
            "attributeSingleOrRepeatable": "repeatable",
            "deprecated": 0,
            "acc": 0.8755471110343933,
            "facets": {
                "A01EA": {
                    "termCode": "A01EA",
                    "termExtendedName": "Strawberries",
                    "termScopeNote": "Berries or small fruits...",
                    "deprecated": 0,
                    "scientificNames": "Fragaria x ananassa Duchene ex Rozier",
                    "commonNames": null,
                    "allFacets": "F01.A05YV$F02.A0ELC$F27.A01EA",
                    "detailLevel": "E",
                    "termType": "r",
                    "acc": 0.9844202399253845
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