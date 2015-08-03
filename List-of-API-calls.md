### Auth API

* `/auth/local` **GET** Authenticate user  
Request: `{"email": "UserEmail", "password": "pass"}`  
Response: `{"token": "..token.."}`

### User API

* `/users` **POST** Create new user    
Request: `{"name": "UserName", "email": "UserEmail", "password": "pass"}`    
Response: `{"token": "..token.."}`

* `/users/me` **GET** Return current user profile  
Response:  
 `{
    "_id": "55b8f992b095cda23dddd695", 
    "email": "test5@gmail.con", 
    "name": "Test5", 
    "provider": "local", 
    "role": "user"
}`

### Research API
* `/researches`  **POST** Create new research.   
Request: ` {
   "title": "title1",
   "tags": ["1", "2", "3"],
   "area": "area1",
   "description": {
       "brief": "short1",
       "detailed": "long1"
    }
}`  
Response: `{"research_id": "55bf7a00b095cdb815232133"}`

* `/researches/{id}`  **GET**   
Response: `{
    "_id": "55bf7a67b095cdb815232134", 
    "area": "area2", 
    "created": "2015-08-03 17:27:51.719000", 
    "description": {
        "brief": "short2", 
        "detailed": "long2"
    }, 
    "researchers": [], 
    "supervisor": "55bf7032b095cd6b7d0346ac", 
    "tags": [
        "1", 
        "3"
    ], 
    "title": "title2"
}`

* `/researches/{id}`  **PUT**   
Request: `{}`
Response: `{}`

* `/researches`  **GET**   
Response: `{
    "researches": [
        {
            "_id": "55bf7a00b095cdb815232133", 
            "area": "area1", 
            "created": "2015-08-03 17:26:08.389000", 
            "description": {
                "brief": "short1", 
                "detailed": "long1"
            }, 
            "researchers": [], 
            "supervisor": "55bf7032b095cd6b7d0346ac", 
            "tags": [
                "1", 
                "2", 
                "3"
            ], 
            "title": "title1"
        }, 
        {
            "_id": "55bf7a67b095cdb815232134", 
            "area": "area2", 
            "created": "2015-08-03 17:27:51.719000", 
            "description": {
                "brief": "short2", 
                "detailed": "long2"
            }, 
            "researchers": [], 
            "supervisor": "55bf7032b095cd6b7d0346ac", 
            "tags": [
                "1", 
                "3"
            ], 
            "title": "title2"
        }
    ]
}`

* `/researches/{id}/join` **POST**  
Request: `{}`  
Response: `{}`

* `/researches/{id}/invite` **POST**  
Request: `{}`  
Response: `{}`

### Forum API

* `/researches/forums/{forum-id}`  **GET**  Return forum.
Response: `{}`

* `/researches/forums/{forum-id}`  **POST**  Add message to forum.
Response: `{}`

* `/researches/{id}/forums`  **POST**  Add new forum for given research.
Request: `{"subject": "Forum subject"}`
Response: `{}`

* `/researches/{id}/forums`  **GET**  Return forums for research.
Response: `{}`

### News API

* `/news` **GET** Returns latest news  
Response: `{
        "news":
        [
            {
                "_id": "55bf7378b095cd8bc1fb81d4",
                "body": "Some body 1",
                "createBy": "55bf7032b095cd6b7d0346ac",
                "created": "2015-08-03 16:58:16.982000",
                "title": "Some title 1"
            },
            {
                "_id": "55bf7382b095cd8bc1fb81d5",
                "body": "Some body 2",
                "createBy": "55bf7032b095cd6b7d0346ac",
                "created": "2015-08-03 16:58:26.322000",
                "title": "Some title 2"
            },
            {
                "_id": "55bf73bbb095cd8bc1fb81d6",
                "body": "Some body 3",
                "createBy": "55bf7032b095cd6b7d0346ac",
                "created": "2015-08-03 16:59:23.839000",
                "title": "Some title 3"
            }
        ]
    }
`

* `/news` **POST** Add new news  
Request: `{"title": "Some title", "body": "Some body"}`  
Response: `{"news_id": "55bf7350b095cd8bc1fb81d3"}`