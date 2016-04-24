Reviews are sent with works, while consuming them by id.

You will get the following data:
* Id
* Title
* Text
* DateAdded 
* User - [[user preview|user]]

### Endpoints:
***
POST: **/api/reviews/** - add a review

Fields:
* Title - **REQUIRED, MAXLENGTH-250**
* Text - **REQUIRED, MAXLENGTH-2000**
* UserId - **REQUIRED** 
* WorkId - **REQUIRED**

***

PUT: **/api/reviews/changePassword** - edit review

Fields:
* Id
* Title - **REQUIRED, MAXLENGTH-250**
* Text - **REQUIRED, MAXLENGTH-2000**
* UserId - **REQUIRED** 
* WorkId - **REQUIRED**

***

DELETE: **api/reviews/{id}** - delete review with id