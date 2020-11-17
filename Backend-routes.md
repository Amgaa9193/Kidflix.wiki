## HTML

***
* `GET/` `StaticPagesController#root`

## API Endpoints
### **`users`**
* `POST /api/users` - signs up new user


### **`session`**
* `POST /api/session` - signs in the user
* `DELETE /api/session` - logs out the user

### **`movies`**
* `GET /api/movies` - fetches all the movies. 
* `GET /api/movies/:id` - fetches the movie that matches the movie_id. 


### **`my_lists`**
* `GET /api/mylists` - returns current_user's Mylist page.
* `DELETE /api/mylists/:user_id/movie_id` - removes a movie from current_user's Mylist page.