![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

This API allows to send feedback containing the FoodEx2 code and its food description (the collected feedback is used to better balance and/or add new data to the training dataset).

**_Note that no user information is stored aside for the provided food description and its FoodEx2 code._**

### Request type:
* **POST**
* **Content-type**: `application/json`
* **x-access-token**: `secretkey`

### Body parameters
* **desc**: description of the food to be coded
* **lang**: language used for describing a particular food (if non-English language is chosen the tool will automatically translate it to English)
* **code**: FoodEx2 code for the provided food description

<table>
<tr>
<td> Status </td> <td> Response </td>
</tr>
<tr>
<td> Error </td>
<td>

```json
{
    "message": "An error occurred while sending the feedback please try the administrator."
}

```

</td>
</tr>
<tr>
<td> Accepted </td>
<td>

```json
{
    "message": "Feedback sent correctly."
}
```

</td>
</tr>
</table>


<p align="right">
   <a href="Private-APIs-‐-get_codes">Next</a>
</p>
<p align="right">
   <a href="private-apis">Previous</a>
</p>