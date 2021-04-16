![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

# Predict_all - Public API
This API returns a list of suggested FoodEx2 codes for each available model.

## Request details:
* **GET**
* **Content-type**: `application/json`

### Parameters
* **desc**: description of the food to be coded in FoodEx2
* **thld**: minimum accuracy (float value between [0,1]) required for each predicted term
* **lang**: language used for describing the food (this will automatically be translated to english)

## Response details:
* **desc**: contains the original description given in input and it's English translation 
 * orig: food description given in input
 * trsl: English translation of the _orig_ field
* **bt**: contains a list of objects defining each predicted base term  (and relative properties)
* **cat**: contains a list of objects defining each predicted facet categories (and relative properties)

<table>
<tr>
<td> Example </td> <td> Response </td>
</tr>
<tr>
<td> http://api_namespace/<br>predict_all?<br>desc=yogurt%20con%20fragole<br>&thld=0.5<br>&lang=it </td>
<td>

```json
{
    "desc": {
        "orig": "yogurt con fragole",
        "trsl": "yogurt with strawberries"
    },
    "bt": [{
            "termCode": "A02NH",
            "termExtendedName": "Yoghurt, cow milk, flavoured",
            "termScopeNote": "The group includes any...",
            "deprecated": 0,
            "allFacets": "A02NH#F02.A0BZ2$F27.A04HG$F28.A0CQZ",
            "detailLevel": "E",
            "termType": "d",
            "acc": 0.591014564037323
        }
    ],
    "cat": [{
            "code": "F04",
            "name": "ingred",
            "label": "Ingredient",
            "scopeNote": "This facet collects ingredients...",
            "attributeReportable": "O",
            "attributeSingleOrRepeatable": "repeatable",
            "deprecated": 0,
            "acc": 0.5359546542167664,
            "facets": [{
                    "termCode": "A01EA",
                    "termExtendedName": "Strawberries",
                    "termScopeNote": "Berries or small fruits from...",
                    "deprecated": 0,
                    "allFacets": "A01EA#F01.A05YV$F02.A0ELC$F27.A01EA",
                    "detailLevel": "E",
                    "termType": "r",
                    "acc": 0.8980035185813904
                }
            ]
        }
    ]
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