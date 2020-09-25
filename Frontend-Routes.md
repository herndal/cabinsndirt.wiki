Frontend Component Tree:
* `Root`
  * `App`
    * `Modal`
    * `Navbar`
    * `Main`
    * `Footer`

Routes will be defined on the `App` and render further components within `Main`


* `/`
  * `Splash`
  * `/signin`
  * `LoginFormContainer`
  * `/signup`
  * `SignupFormContainer`
* `/discover`
  * `LocationsIndex`
    * `Map`
    * `LocationIndexItem`
* `/users/:id`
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

Bonus routes/components:
* `/users/:id`
  * `UserProfile`
    * `UserReviews`
  * `LocationForm`