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
* Id
* Title
* Text
* UserId 
* WorkId

***

PUT: **/api/reviews/changePassword** - edit review

Fields:
* Id
* Title
* Text
* UserId 
* WorkId

***

DELETE: **api/reviews/{id}** - delete review with id