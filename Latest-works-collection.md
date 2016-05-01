### Endpoints:

***
GET: **/api/latestCollection** - get latest viewed works collection paginated for current logged user. For sample response and pagination options see [[api/works endpoint|Literature-works]].

***
POST: **/api/latestCollection/add/{workId}** - add work with workId to latest viewed collection of currently logged user.

***
DELETE: **/api/latestCollection/delete/{workId}** - delete work with workId from latest viewed collection of currently logged user.
