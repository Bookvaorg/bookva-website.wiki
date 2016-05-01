### Endpoints:

***
GET: **/api/readCollection** - get read works collection paginated for current logged user. For sample response and pagination options see [[api/works endpoint|Literature-works]].

***
POST: **/api/readCollection/add/{workId}** - add work with workId to read collection of currently logged user.

***
DELETE: **/api/readCollection/delete/{workId}** - delete work with workId from read collection of currently logged user.
