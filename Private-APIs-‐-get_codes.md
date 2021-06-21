![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

This API allows to request, subject to valid authentication, FoodEx2 codes which have few examples in the taining dataset. These codes can be improved by [posting feedbacks](post_feedback) (e.g. from frontend). The feedback collected are used to better balance the training dataset and hence re-train the models.

The response contains a list of random FoodEx2 codes (from the _unsure_ codes dataset) and their interpretation in English (using MTX FoodEx2 catalogue).

### Request type:
* **POST**
* **Content-type**: `application/json`
* **x-access-token**: `secretkey`

### Body parameters
* **n**: number of codes requested (integer value between [1, 100])

<table>
<tr>
<td> Status </td> <td> Response </td>
</tr>
<tr>
<td> Error </td>
<td>

```json
{
    "message": "Sorry can return only a minimum of one and a maximum of 100 FoodEx2 codes. Try again."
}

{
    "message": "An error occurred while getting the codes please contact the administrator."
}
```

</td>
</tr>
<tr>
<td> Accepted </td>
<td>

```json
{
    "26012": {
        "fullCode": "A0BX9#F09.A0EVR$F09.A0EXH$F10.A077K$F28.A07MQ",
        "fullDesc": "Fruit / vegetable juices and nectars # Fortification-agent . Dietary fibre $ Fortification-agent . Calcium $ Qualitative-info . Without added sugar $ Process . Dilution"
    },
    "38882": {
        "fullCode": "A0F7X#F04.A046P",
        "fullDesc": "Table-top sweeteners in tablets # Ingredient . Aspartame"
    },
    "492871": {
        "fullCode": "A0F0V#F04.A001C$F04.A047E$F04.A02LZ$F10.A077J",
        "fullDesc": "Porridge (ready to eat) # Ingredient . Rice and similar- $ Ingredient . Vanilla essence $ Ingredient . Cow milk, semi skimmed (half fat) $ Qualitative-info . With added sugar"
    }
}
```

</td>
</tr>
</table>


<p align="right">
   <a href="official-guideline">Next</a>
</p>
<p align="right">
   <a href="Private-APIs-‐-post_feedback">Previous</a>
</p>