In our app we use [token-based authentication](http://bitoftech.net/2014/06/01/token-based-authentication-asp-net-web-api-2-owin-asp-net-identity/).

### Endpoints:
***
GET: **/Token** - get token to access endpoints, that need authorization
You should send headers:
* grant_type : "password"
* username : "your username"
* password : "your password"

***
POST: **/api/account/register**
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