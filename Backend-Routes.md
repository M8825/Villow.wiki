# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`


## API Endpoints

### `users`

+ `POST /api/users` - sign up a user and logs them in
+ `GET /api/users/:id` - returns the user information for a single user
+ `PATCH /api/users/:id` - allows user to edit their account information (require logged_in)


### `session`

+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out


### `listings`

+ `GET /api/listings` - returns relevant listing (filtered by data/params)
+ `GET /api/listings/:id` - returns listing information
+ `POST /api/listings` - creates a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listings/:id` - remove a listing

### `favorites`

+ `POST /api/favorites` - add listing to favorites
+ `DELETE /api/favorites/:id` - remove listing from favorites
