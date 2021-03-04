![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

# Post_feedback - Private API
This API allows to post a  feedback containing the FoodEx2 code and its food description (feedback collected are used to re-train the models).

**_Note that only the food description and its FoodEx2 code are stored._**

### Request type:
* **POST**
* **Content-type**: `application/json`
* **x-access-token**: `secretkey`

### Body parameters
* **desc**: text in English which describe the FoodEx2 code provided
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
   <a href="get_codes">Next</a>
</p>
<p align="right">
   <a href="predict_all">Previous</a>
</p>