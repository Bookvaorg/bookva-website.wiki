### Endpoints:
***
GET: **/api/works/** - get works preview list paginated.
If you send data below url-encoded, you can customize pagination.
* Page - default 1
* PageSize - default 10
* FieldName - field to sort on (default title)
* Order - sort order, "ascending"(by default) or "descending"

Sample response :

`[  
  {
   "id": 2,
    "title": "11/22/63",
    "description": "Этот роман безоговорочно признают лучшей книгой Стивена Кинга и миллионы фанатов писателя, и серьёзные литературные критики. …Убийство президента Кеннеди стало самым трагическим событием американской истории ХХ века. Тайна его до сих пор не раскрыта. Но что, если случится чудо? Если появится возможность отправиться в прошлое и предотвратить катастрофу? Это предстоит выяснить обычному учителю из маленького городка Джейку Эппингу, получившему доступ к временному порталу. Его цель — спасти Кеннеди. Но какова будет цена спасения?",
    "status": "Posted",
    "isAnonymous": false,
    "coverSource": null,
    "authors": [
      {
        "id": 5,
        "displayName": "Стивен  Кинг",
        "pictureSource": null
      }
    ]
  }
]`

***

GET: **/api/works/{id}** - Get work by id.

You will get following information:
* Id
* Title
* Description
* Extract1
* Extract2
* Extract3
* DateAdded
* YearCreated - short, optional
* Status - string, one of the following "Posted", "Drafted", "Hidden"
* Text
* IsAnonymous - shows wheter to show author or not
* CoverSource
* Authors (collection of author previews(see [[Authors API|authors]]) of this work)
* Reviews (collection of reviews related to this work) [[More info|reviews]]
* Genres
* Keywords
* TotalVotes
* CurrentUserVote
* AverageRating

***

POST: **/api/works/** - create new work

Fields:
* Id 
* Title - **REQUIRED, MAXLENGTH-50**
* Description - **REQUIRED, MAXLENGTH-1000**
* Extract1 - **REQUIRED, MAXLENGTH-4000**
* Extract2 - **MAXLENGTH-4000**
* Extract3 - **MAXLENGTH-4000**
* YearCreated - short, optional
* Text - **REQUIRED**
* IsAnonymous - shows wheter to show author or not
* CoverSource - **REQUIRED, MAXLENGTH-255**
* PreviewCoverSource - **REQUIRED, MAXLENGTH-255**
* AuthorsIds (collection of authorIds (of int type))
* Genres - { id, value} - in case of new value leave id empty or set null
* Keywords - { id, value} - in case of new value leave id empty or set null

***

POST: **/api/works/filter** - get works preview list paginated.
Send this fields to filter(you can specify only some of them):
* Page - default 1
* PageSize - default 10
* FieldName - field to sort on (default title)
* Order - sort order, "ascending"(by default) or "descending"
* Title" - string that title must contain
* YearCreated - year works are was created
* AuthorIds - array of authors' ids
* GenresIds - array of genres' ids
* KeywordsIds - array of keywords' ids

Sample json to send in body:

`{`
    `"page":"1",`
    `"pageSize":"10",`
    `"fieldName": "id",`
    `"order" : "descending",`
    `"title" :"зел",`
    `"yearCreated": "",`
    `"authorIds": [2,4],`
    `"genresIds": [2,1],`
    `"keywordsIds" :[2,5]`
`}`
***

PUT: **/api/works/** - edit work

Fields:
* Id
* Title - **REQUIRED, MAXLENGTH-50**
* Description- **REQUIRED, MAXLENGTH-1000**
* Extract1 - **REQUIRED, MAXLENGTH-4000**
* Extract2 - **MAXLENGTH-4000**
* Extract3 - **MAXLENGTH-4000**
* YearCreated - short, optional
* Status - string, one of the following "Posted", "Drafted", "Hidden"
* Text - **REQUIRED**
* IsAnonymous - shows wheter to show author or not
* CoverSource - **REQUIRED, MAXLENGTH-255**
* PreviewCoverSource - **REQUIRED, MAXLENGTH-255**
* AuthorsIds (collection of authorIds (of int type))
* Genres - { id, value} - in case of new value leave id empty or set null
* Keywords - { id, value} - in case of new value leave id empty or set null

***
POST: **/api/works/changePicture** - change cover in work with id

Fields:
* image - attached image

***
POST: **/api/works/{id}/rate/{mark}** - rate work

User MUST be authorized to rate and own this work.
Parameters:
* id - work id
* mark - setted mark

***
POST: **/api/works/{id}/changeStatus/{status}** - change work status

User MUST be authorized to rate and it must be HIS work.
Parameters:
* id - work id
* status - string, one of the following "Posted", "Drafted", "Hidden"