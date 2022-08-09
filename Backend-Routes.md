# Backend Routes 

## HTML 

+ `GET /` - `StaticPagesController#root`

## API Endpoints 

### `users`
+ `GET /api/users/:id` - returns user's information (show)
+ `POST /api/users` - sign up user (create)

### `session`
+ `POST /api/session` - logs user in (create)
+ `DELETE /api/session` - logs user out (destroy)

### `restaurants`
+ `GET /api/restaurants` - displays all restaurants (show)
+ `GET /api/restaurants/:id` - displays specific restaurant (show)
+ `POST /api/restaurants/` - creates new restaurants (create)
+ `PATCH /api/restaurants/:id` - updates restaurant info (update)
+ `DELETE /api/restaurants/:id` - deletes a restaurant (destroy)

### `reservations`
+ `GET /api/reservations/:id` - displays current reservation (show)
+ `POST /api/reservations` - creates a reservation (create)
+ `PATCH /api/reservations/:id` - modifies a reservation (update)
+ `DELETE /api/reservations/:id` - cancels a reservation (destroy)

### `reviews`
+ `GET /api/reviews/` - displays all reviews 
+ `POST /api/reviews` - creates a review (create)
+ `PATCH /api/reviews/:id` - edits a review (update)
+ `DELETE /api/reviews/:id` - deletes a review (destroy)

### `favorites`
+ `GET /api/favorites` - shows favorite restaurants (show)
+ `POST /api/favorites` - saves a restaurant to favorites (create)
+ `DELETE /api/favorites/:id` - removes a restaurant from favorites (destroy) 