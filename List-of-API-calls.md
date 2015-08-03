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
Request: `{}`  
Response: `{}`

* `/researches/{id}`  **GET**   
Response: `{}`

* `/researches/{id}`  **PUT**   
Request: `{}`
Response: `{}`

* `/researches?keyword={keyword}&active={true}`  **GET**   
Response: `{}`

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
Response: `{}`

* `/news` **POST** Add new news  
Request: `{"title": "Some title", "body": "Some body"}`  
Response: `{"news_id": "5346356453535"}`
