### Auth API

* `/auth/local` **GET** Authenticate user  
``` javascript
//Request 
{
 "email": "UserEmail",
 "password": "pass"
}

//Response 200
{
 "token":"eyJhbGciOiJIUzI1NiIsImV4cCI6MTQzODY1MDQ4MSwiaWF0IjoxNDM4NjE0NDgxfQ.IjU1YmY3MDMyYjA5NWNkNmI3ZDAzNDZhYyI.xV9uFl_pMN2xviYxkiNapLzIBzRANVfYR2TDzv5vPWg"
}
```

### User API

* `/users` **POST** Create new user    
``` javascript
//Request
{
    "name": "UserName",
    "email": "UserEmail",
    "password": "pass"
}

//Response 201
{
 "token":"eyJhbGciOiJIUzI1NiIsImV4cCI6MTQzODY1MDQ4MSwiaWF0IjoxNDM4NjE0NDgxfQ.IjU1YmY3MDMyYjA5NWNkNmI3ZDAzNDZhYyI.xV9uFl_pMN2xviYxkiNapLzIBzRANVfYR2TDzv5vPWg"
}
```
* `/users/me` **GET** Return current user profile  
``` javascript
//Response 200
{
    "_id": "55b8f992b095cda23dddd695", 
    "email": "test5@gmail.con", 
    "name": "Test5", 
    "provider": "local", 
    "role": "user"
}
```

### Research API
* `/researches`  **POST** Create new research.
``` javascript
// Request
{
    "title": "title1",
    "tags": ["1", "2", "3"],
    "area": "area1",
    "description": {
        "brief": "short1",
        "detailed": "long1"
     }
}

//Response 201
{
    "research_id": "55bf7a00b095cdb815232133"
}
```

* `/researches/{id}`  **GET**
``` javascript   
//Response 200
{
  "area": "area1",
  "created": "2015-09-03 00:47:39",
  "description": {
    "brief": "Brief Desc 1",
    "detailed": "Detailed Desc 1"
  },
  "researchers": [
    "m2@gmail.com"
  ],
  "status": "active",
  "supervisor": {
    "email": "m1@gmail.com",
    "id": "55e76cea9591cc06082dcb2e",
    "name": "User1"
  },
  "tags": [
    "t1",
    "t2",
    "t3"
  ],
  "title": "TestResearch1"
}`
```

* `/researches/{id}`  **PUT**   

* `/researches`  **GET**   
``` javascript
//Response:
{
    "researches": [
        {
            "area": "area1",
            "created": "2015-08-24 15:34:32",
            "description": {
                "brief": "Brief Desc 1",
                "detailed": "Detailed Desc 1"
            },
            "researchers": [],
            "status": "active",
            "supervisor": {
                "email": "kavf.mukola@gmail.com",
                "id": "55db0f099591cc0d5c962573",
                "name": "MyName2"
            },
            "tags": [
                "t1",
                "t2",
                "t3"
            ],
            "title": "TestResearch2"
        },
        {
            "area": "area2",
            "created": "2015-08-24 15:34:41",
            "description": {
                "brief": "Brief Desc 2",
                "detailed": "Detailed Desc 2"
            },
            "researchers": [
                "kavf.mukola@gmail.com"
            ],
            "status": "inactive",
            "supervisor": {
                "email": "kavf.mukola@gmail.com",
                "id": "55db0f099591cc0d5c962573",
                "name": "MyName2"
            },
            "tags": [
                "t1",
                "t2"
            ],
            "title": "TestResearch2"
        },
        {
            "area": "area1",
            "created": "2015-09-03 00:47:16",
            "description": {
                "brief": "Brief Desc 1",
                "detailed": "Detailed Desc 1"
            },
            "researchers": [],
            "status": "active",
            "supervisor": {
                "email": "m1@gmail.com",
                "id": "55e76cea9591cc06082dcb2e",
                "name": "User1"
            },
            "tags": [
                "t1",
                "t2",
                "t3"
            ],
            "title": "TestResearch1"
        },
        {
            "area": "area1",
            "created": "2015-09-03 00:47:39",
            "description": {
                "brief": "Brief Desc 1",
                "detailed": "Detailed Desc 1"
            },
            "researchers": [
                "m2@gmail.com"
            ],
            "status": "active",
            "supervisor": {
                "email": "m1@gmail.com",
                "id": "55e76cea9591cc06082dcb2e",
                "name": "User1"
            },
            "tags": [
                "t1",
                "t2",
                "t3"
            ],
            "title": "TestResearch1"
        },
        {
            "area": "area2",
            "created": "2015-09-03 01:08:40",
            "description": {
                "brief": "Brief Desc 2",
                "detailed": "Detailed Desc 2"
            },
            "researchers": [],
            "status": "active",
            "supervisor": {
                "email": "m1@gmail.com",
                "id": "55e76cea9591cc06082dcb2e",
                "name": "User1"
            },
            "tags": [
                "t1",
                "t2",
                "t3"
            ],
            "title": "TestResearch2"
        }
    ]
}
```

* `/researches/{id}/join` **POST**  

* `/researches/{id}/invite` **POST**  

### Forum API

* `/researches/forums/{forum-id}`  **GET**  Return forum.
``` javascript
//Response
{
    "forum": {
        "_id": "55c08c11b095cd60eca54917", 
        "createBy": "55bf7032b095cd6b7d0346ac", 
        "created": "2015-08-04 12:55:29.284000", 
        "research": "55bf7a00b095cdb815232133", 
        "subject": "forum_1"
    }, 
    "messages": [
        {
            "_id": "55c08da9b095cd57883ff8e6", 
            "createBy": "55bf7032b095cd6b7d0346ac", 
            "created": "2015-08-04 13:02:17.220000", 
            "forum": "55c08c11b095cd60eca54917", 
            "message": "message_1"
        }, 
        {
            "_id": "55c08db2b095cd57883ff8e7", 
            "createBy": "55bf7032b095cd6b7d0346ac", 
            "created": "2015-08-04 13:02:26.555000", 
            "forum": "55c08c11b095cd60eca54917", 
            "message": "message_2"
        }, 
        {
            "_id": "55c08db8b095cd57883ff8e8", 
            "createBy": "55bf7032b095cd6b7d0346ac", 
            "created": "2015-08-04 13:02:32.818000", 
            "forum": "55c08c11b095cd60eca54917", 
            "message": "message_3"
        }, 
        {
            "_id": "55c08dbcb095cd57883ff8e9", 
            "createBy": "55bf7032b095cd6b7d0346ac", 
            "created": "2015-08-04 13:02:36.452000", 
            "forum": "55c08c11b095cd60eca54917", 
            "message": "message_4"
        }
    ]
}
```
* `/researches/forums/{forum-id}`  **POST**  Add message to forum.
``` javascript
//Request
{ 
    "message": "message_4"
}

//Response
{
    "message_id": "55c08dbcb095cd57883ff8e9"
}
```

* `/researches/{id}/forums`  **POST**  Add new forum for given research.
``` javascript
//Request
{ 
    "subject": "forum_1"
}

//Response
{
    "forum_id": "55c08c11b095cd60eca54917"
}
```

* `/researches/{id}/forums`  **GET**  Return forums for research.
``` javascript
//Response
{
    "forums": [
        {
            "_id": "55c08c11b095cd60eca54917", 
            "createBy": "55bf7032b095cd6b7d0346ac", 
            "created": "2015-08-04 12:55:29.284000", 
            "research": "55bf7a00b095cdb815232133", 
            "subject": "forum_1"
        }, 
        {
            "_id": "55c08c9ab095cd60eca54918", 
            "createBy": "55bf7032b095cd6b7d0346ac", 
            "created": "2015-08-04 12:57:46.954000", 
            "research": "55bf7a00b095cdb815232133", 
            "subject": "forum_2"
        }
    ]
}
```
### News API

* `/news` **GET** Returns latest news
``` javascript
// Response: 
{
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
```

* `/news` **POST** Add new news  
```javascript
//Request
{
    "title": "Some title",
    "body": "Some body"
}

//Response 201
{
    "news_id": "55bf7350b095cd8bc1fb81d3"
}
```