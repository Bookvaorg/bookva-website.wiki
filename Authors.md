### Endpoints:
***
GET: **/api/authors/** - get authors list
If you send data below url-encoded, you will get paginated list.
* Page
* PageSize

***

GET: **/api/authors/{id}** - Get author by id.

You will get following information:
* Id
* Name
* Surname
* PictureSource (url to get picture)
* Pseudonym
* UsePseudonym (bool field, shows whether to use Name+Surname or Pseudonym while showing info about book.
* DateOfBirth 
* Works (collection of work previews (see [[Literature Works API|literature-works]]) of this author)

***

POST: **/api/authors/** - create new author

Fields:
* Name  - **REQIURED, MAXLENGTH-30**
* Surname - **REQIURED, MAXLENGTH-30**
* PictureSource (url to get picture) - **REQIURED, MAXLENGTH-255**
* PreviewPictureSource (url to get preview picture) - **REQIURED, MAXLENGTH-255**
* Pseudonym - **MAXLENGTH-35**
* UsePseudonym (bool field, shows whether to use Name+Surname or Pseudonym while showing info about book). - **REQIURED**
* DateOfBirth  - **REQIURED**

***

PUT: **/api/author/** - edit author

Fields:
* Id  - **REQIURED0**
* Name - **REQIURED, MAXLENGTH-30**
* Surname - **REQIURED, MAXLENGTH-30**
* PictureSource (url to get picture) - **REQIURED, MAXLENGTH-255**
* PreviewPictureSource (url to get preview picture) - **REQIURED, MAXLENGTH-255**
* Pseudonym - **MAXLENGTH-35**
* UsePseudonym (bool field, shows whether to use Name+Surname or Pseudonym while showing info about book. - **REQIURED**
* DateOfBirth  - **REQIURED**

***
POST: **/api/authors/changePicture/{id}** - change picture in author with id
Fields:
* image - attached image