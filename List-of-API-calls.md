### User API

### Research API

* `/researches`  **POST** Create new research.   
Request: `{}`  
Response: `{}`

* `/researches/{id}`  **GET**   
Response: `{}`

* `/researches/{id}`  **PUT**   
Request: `{}`
Response: `{}`

* `/researches/{id}/forums`  **GET**  Return list of forums for given research.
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

* `/news?page={0}&size={10}` **GET** Returns latest news  
Response: `{}`

* `/news` **POST** Add new news  
Request: `{"title": "Some title", "body": "Some body"}`  
Response: `{}`
