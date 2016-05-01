### Endpoints:

***
GET: **/api/favourites** - get favourite collection paginated for current logged user. For sample response and pagination options see [[api/works endpoint|Literature-works]].

***
POST: **/api/favourites/add/{workId}** - add work with workId to favourites collection of currently logged user.

***
DELETE: **/api/favourites/delete/{workId}** - delete work with workId fromfavourites collection of currently logged user.

