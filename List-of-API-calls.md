### Auth API

* `/auth/local` **GET** Authenticate user  
``` javascript
//Request 
{
 "email": "UserEmail",
 "password": "pass"
}

//Response 200:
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

//Response 201:
{
 "token":"eyJhbGciOiJIUzI1NiIsImV4cCI6MTQzODY1MDQ4MSwiaWF0IjoxNDM4NjE0NDgxfQ.IjU1YmY3MDMyYjA5NWNkNmI3ZDAzNDZhYyI.xV9uFl_pMN2xviYxkiNapLzIBzRANVfYR2TDzv5vPWg"
}
```
* `/users/me` **GET** Return current user profile  
``` javascript
//Response 200:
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

//Response 201:
{
    "research_id": "55bf7a00b095cdb815232133"
}
```

* `/researches/{id}`  **GET** Returns research details
``` javascript   
//Response 200:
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

* `/researches/{id}`  **PUT**  Updates research
```javascript
//Request
{
    "title": "TestResearch2",
    "tags": ["t1", "t2"],
    "area": "area2",
    "description": {
        "brief": "Brief Desc 2",
        "detailed": "Detailed Desc 2"
    },
    "status": "inactive"
}
//Response 200:
{
  "research_id": "55e76e7b9591cc06082dcb32"
}
```
* `/researches`  **GET** List of all researches
``` javascript
//Response 200:
{
  "researches": [
    {
      "_id": "55e76e649591cc06082dcb31",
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
      "_id": "55e76e7b9591cc06082dcb32",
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
      "_id": "55e773689591cc06082dcb33",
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

* `/researches/{id}/join` **POST** Request ti join research
```javascript
//Request
{
    "text": "DEF"
}
//Response 200:
{
  "message": "Request to join was send to m1@gmail.com"
}
```

* `/researches/{id}/invite` **POST** Invite person to join research
```javascript
//Request
{
    "text": "DEF",
    "email":"m2@gmail.com"
}
//Response 200:
{
  "message": "Invitation send to m2@gmail.com"
}
```

### Forum API

* `/researches/forums/{forum-id}`  **GET**  Return forum.
``` javascript
//Response 200:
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

//Response 200:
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

//Response 201:
{
    "forum_id": "55c08c11b095cd60eca54917"
}
```

* `/researches/{id}/forums`  **GET**  Return forums for research.
``` javascript
//Response 200:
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
// Response 200: 
{
  "news": [
    {
      "_id": "55e779049591cc1028c321fc",
      "body": "body3",
      "created": "2015-09-03 01:32:36",
      "createdBy": {
        "email": "m1@gmail.com",
        "id": "55e76cea9591cc06082dcb2e",
        "name": "User1"
      },
      "title": "title3"
    },
    {
      "_id": "55e779149591cc1028c321fd",
      "body": "body2",
      "created": "2015-09-03 01:32:52",
      "createdBy": {
        "email": "m1@gmail.com",
        "id": "55e76cea9591cc06082dcb2e",
        "name": "User1"
      },
      "title": "title2"
    },
    {
      "_id": "55e779199591cc1028c321fe",
      "body": "body1",
      "created": "2015-09-03 01:32:57",
      "createdBy": {
        "email": "m1@gmail.com",
        "id": "55e76cea9591cc06082dcb2e",
        "name": "User1"
      },
      "title": "title1"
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

//Response 201:
{
    "news_id": "55bf7350b095cd8bc1fb81d3"
}
```