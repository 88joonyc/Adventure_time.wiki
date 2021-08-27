# API-Routes
 
This web app uses the following API routes to dynamically update pages

### Events 
A logged in user may delete one of their own events, removing it from the list of visible events without causing a refresh/redirect.
* POST /api/post/:id(\d+)/comments
* PUT or PATCH /api/post/:id(\d+)
* DELETE /api/comments/:id(\d+)


### Tickets
A logged in user can register or unregister for tickets with visible confirmation without causing a refresh/redirect.
* POST /api/post/:id/likes
* POST /api/comments/:id/likes
* DELETE /api/post/:id/likes
* DELETE /api/comments/:id/likes


### Hearts
A logged in user can like or unlike an event with visible confirmation without causing a refresh/redirect.
* POST /api/post/:id/likes
* DELETE /api/post/:id/likes