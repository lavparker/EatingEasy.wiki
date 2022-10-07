# Frontend Routes and Components 

The routes defined in `App` below, will render components between the `NavBar` and the `Footer`. 

## If logged out: 
+ `/`
  + `Splash`
+ `/login`
  + `sessionForm`
+ `/signup`
  + `sessionForm`
+ `/search`
  + `searchBar`
+ `/restaurant/:restaurantId`
  + `restaurantItem`
  + `restaurantReviews`
  + `restaurantReservations`

## If logged in: 
+ `/users/:userId`
 + `userInfo`
 + `userReservations(upcoming)`
 + `pastReservations`
  + `writeAReview`
  + `rateARestaurant`
+ `/`
  + `Splash`
+ `/logout`
+ `/search`
  + `searchBar`
+ `/restaurant/:restaurantId`
  + `restaurantItem`
  + `restaurantReviews`
  + `restaurantReservations`
