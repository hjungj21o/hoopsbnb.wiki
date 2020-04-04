## Frontend File Tree
* Root
  * App
    * NavBar
      * Search Component
    * Main Components
    * Footer

## Main Components
* `/`
  * Index splash page

* `/signup`
  * SessionForm

* `/login`
  * SessionForm

* `/users/UserId`
  * user's profile page
     * nested - user's bookings page
     * nested - user's arenas page

* `/arenas`
  * arenas' index page
     * nested - arenas reservation(BookingForm)
     * nested - arenas reviews index
     * nested - arenas reviews(ReviewsForm)

* `/arenas/arenaId`
  * arenas' show page