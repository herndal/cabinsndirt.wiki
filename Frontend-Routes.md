Frontend Component Tree:
* `Root`
  * `App`
    * `Navbar`
    * `Main`
    * `Footer`

Routes will be defined on the `App` and render further components within `Main`


* `/`
  * `Splash`
  * `/signin`
  * `SessionForm`
  * `/signup`
  * `CreateUserForm`
* `/discover`
  * `LocationsIndex`
    * `Map`
    * `LocationIndexItem`
* `/users/:id`
  * `UserProfile`
  * `UserCalendar`
  * `UserReservations`
    * `EditReservationForm`
* `/locations/:id`
  * `LocationDetail`
    * `LocationAmenities`
    * `LocationHost`
    * `ReviewsIndex`
      * `ReviewItem`
  * `LocationPin`
  * `ReservationForm`