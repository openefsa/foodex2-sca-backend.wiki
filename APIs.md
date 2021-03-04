![European Food Safety Authority](https://www.efsa.europa.eu/themes/custom/efsa_theme/logo.svg)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

The following section describes the APIs exposed by FoodEx2 SCA, their requirements and how they can be used. To expose these APIs, FoodEx2 SCA makes use of the Flask micro web framework written in Python. The REST APIs, made available through FoodEx2 SCA back-end, can be called via GET/POST JSON requests using the `application/json` MIME type. Thus, a JSON response will be returned based on the request or interaction made.

The Foodex2 SCA backend exposes two types of API groups:
* **Public APIs**: this type of API accepts any JSON request (with no permission field in the HTTP header);
* **Private API**: this type of API can only accept JSON requests with credentials in the authorization field.

_Please note that since the tool is under development and testing phase, no official API namespace is provided, the information present may be changed frequently during the platform implementation process._

<p align="right">
   <a href="predict">Next</a>
</p>
<p align="right">
   <a href="Home">Previous</a>
</p>