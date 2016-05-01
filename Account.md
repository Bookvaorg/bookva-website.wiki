In our app we use [token-based authentication](http://bitoftech.net/2014/06/01/token-based-authentication-asp-net-web-api-2-owin-asp-net-identity/).

### Endpoints:

***
GET: **/api/account** - get user info - **Authorized**

Fields:
* Id 
* Username 
* Email
* RegistrationDate 
* PictureSource 
* AuthorId


***
POST: **/Token** - get token to access endpoints, that need authorization

You should send following fields urlencoded:
* grant_type : "password"
* username : "your username"
* password : "your password"

***
POST: **/api/account/register** 

_NOTE: Password must contain at least one digit, one lowercase letter and the total length must be more than 6 symbols._

Fields:
* Email
* Login
* Password

***
POST: **/api/account/resetpassword**

Fields:
* Email
* Password

***
POST: **/api/account/changePicture**

Fields:
* image - attached image