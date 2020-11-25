# Predict
This API returns a list of suggested FoodEx2 codes for the given food description and the specified model.

### Parameters
* **text**: text in English which describe the food to codify in FoodEx2
* **model**: model to query 
  * **BT** : query baseterm model,
  * **CAT**: query categories model,
  * **F`xy`**: query facets in category (x between [0,3] - y between [1,9]) 
* **threshold**: minimum percentage of accuracy (between [0,1]) each term has to have in order to be returned

<table>
<tr>
<td> Example </td> <td> Response </td>
</tr>
<tr>
<td> htttp://api_namespace/predict?text=chocolate+bar+with+hazelnuts&model=BT&threshold=0.8 </td>
<td>

```json
{
    "BT": {
        "A034R": {
            "termCode": "A034R",
            "termExtendedName": "Chocolate coated confectionery",
            "termScopeNote": "The group includes any type of Chocolate coated confectionery, apart from the different bars present on the market and coated with chocolate that are included in a specific bar group. The part consumed/analysed is by default the whole or a portion of it representing the observed heterogeneity.\u00a3https://www.google.co.uk/search?tbm=isch&q=Chocolate coated confectionery",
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
            "termScopeNote": "The group includes any type of Filled chocolate, e.g. chocolate with nuts or chocolate with raisins and many other types of filling / inclusions. All the characterising ingredients should be reported with additional facet descriptors. The part consumed/analysed is by default the whole or a portion of it representing the observed heterogeneity.\u00a3https://www.google.co.uk/search?tbm=isch&q=Filled chocolate",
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
<td> htttp://api_namespace/predict?text=chocolate+bar+with+hazelnuts&model=F04&threshold=0.25 </td>
<td>

```json
{
    "F04": {
        "A014L": {
            "termCode": "A014L",
            "termExtendedName": "Hazelnuts",
            "termScopeNote": "Tree nuts from the plant classified under the species Corylus avellana L., commonly known as Hazelnuts or Cobnuts or Common hazelnut. The part consumed/analysed is not specified. When relevant, information on the part consumed/analysed has to be reported with additional facet descriptors. In case of data collections related to legislations, the default part consumed/analysed is the one defined in the applicable legislation.\u00a3https://en.wikipedia.org/wiki/Hazelnuts\u00a3https://www.google.co.uk/search?tbm=isch&q=Hazelnuts",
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
            "termScopeNote": "The group includes Spreadable chocolate products based on cacao ingredients, different types of fats and very often nut derivatives. For example chocolate-hazelnut spread like nutella and other similar brands are included in this group. The part consumed/analysed is by default the whole or a portion of it representing the observed heterogeneity.\u00a3https://en.wikipedia.org/wiki/Chocolate_spread\u00a3https://www.google.co.uk/search?tbm=isch&q=Chocolate spread",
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