# Backend Routes
## HTML
  * `GET / StaticPagesController#root`
## API Endpoints
### `users`
  * `GET /api/users` - returns the user information
  * `POST /api/users` - sign up
### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out
### `my_list`
  * `GET /api/my_list` - returns user's myList
### `my_list_item`
  * `POST /api/my_list_item` - adds movie to my_list
  * `POST /api/my_list_item/:id` - deletes movie from my_list
### `movies`
  * `GET /api/movies` - returns all movies
  * `GET /api/movies/:id` - returns movie
### `likes`
  * `POST /api/likes` - add a like to a movie
  * `DELETE /api/likes/:like_id` - unlike a movie

Note: likes does not include a GET route because we will have these routes render the api/movie/show.json.jbuilder view.