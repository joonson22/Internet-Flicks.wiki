# Backend Routes
## HTML
  * `GET / StaticPagesController#root`
## API Endpoints
### `users`
  * `GET /api/users` - returns the user information
  * `POST /api/users` - sign up
  * `GET /api/user/my_list` - returns user's myList
  * `POST /api/user/my_list/movie_id` - adds movie to my_list
  * `DELETE /api/user/my_list/movie_id` - deletes movie from my_list
### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out
### `movies`
  * `GET /api/movies` - returns all movies
  * `GET /api/movies/:id` - returns movie
### `likes`
  * `POST /api/movie/:movie_id/likes` - like a movie
  * `DELETE /api/movie/:movie_id/likes` - unlike a movie

Note: likes does not include a GET route because we will have these routes render the api/movie/show.json.jbuilder view.