![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# &#9888; The following wiki is under update and therefore may be subject to changes until official release

The following sections will technically describe the APIs available in FoodEx2 SCA, their requirements and how they can be used. The SCA FoodEx2 SCA backend uses Flask to expose its APIs, which are only able to return or accept JSON information using the `application/json` MIME type.

The Foodex2 SCA backend displays two types of API groups:
* Public APIs: this type of API accepts any request (without authorization field in the HTTP header),
* Private API: this type of API can only accept requests with credentials in the authorization field.

_Please note that since the tool is still in the testing phase, no official API namespace is provided, the information present may be changed frequently during the platform development process._

<p align="right">
   <a href="predict">Next</a>
</p>
<p align="right">
   <a href="Home">Previous</a>
</p>