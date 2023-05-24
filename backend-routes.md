## HTML

* ```GET /``` - ```PageController#FrontendIndex```
## API Endpoints

## ```users```

* ```GET /api/users``` - returns the User Search feature and user information
* ```POST /api/users``` - sign up
## ```session```

* ```GET /api/session``` - restore session
* ```POST /api/session``` - login
* ```DELETE /api/session``` - logout
## ```posts```

* ```GET /api/posts``` - returns relevant posts, filtered by params
* ```GET /api/posts/:id``` - returns post
* ```POST /api/posts ``` - creates a post
* ```PATCH /api/posts/:id``` - edit a post
* ```DELETE /api/posts/:id``` - remove a post
## ```likes```

* ```POST /api/likes``` - like a chirp
* ```DELETE /api/likes/:id``` - unlike a chirp

## Bonus API Endpoints
## ```comments```
* ```POST /api/comments``` - create a comment
* ```DELETE /api/comments/:id``` - delete a comment
* ```PATCH /api/comments/:id``` - updating a comment