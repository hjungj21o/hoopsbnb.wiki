## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
  * `POST/api/session` - login existing user
  * `DELETE/api/session` - logout current user

### `user`
  * `POST/api/users` - new user sign up
  * `GET/api/user/userId` - show user profile page
  
### `arenas`
  * `GET/api/arenas` - shows all arenas (filtered by `data`/`params`)
  * `GET/api/arena/arenaId` - shows specific arena upon clicking
  * `POST/api/arenas` - **BONUS** create new arena
  * `DELETE/api/arena/arenaId` - **BONUS** deletes existing arena

### `bookings`
  * `GET/api/user/userId/bookings` - shows all bookings for the given user
  * `GET/api/user/userId/booking/bookingId` - shows a specific booking from the user
  * `POST/api/user/userId/bookings` - creates a new booking
  * `DELETE/api/user/userId/bookings/bookingId` - deletes selected booking
  
### `reviews` 
  * `GET/api/arena/arenaId/reviews` - Shows all reviews of a selected Arena
  * `POST/api/arena/arenaId/review` - New review submit
  * `PATCH/api/arena/arenaId/review/reviewId` - Edit selected review
  * `DELETE/api/arena/arenaId/review/reviewId` - Delete review

### `search`
