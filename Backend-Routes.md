## HTML
* `GET / - StaticPagesController#root`

## API Endpoints

## session
* `POST /api/session - log in`
* `DELETE /api/session - log out`

## users
* `POST /api/users - create an account`
* `GET /api/users/:id - read user profile`
* `PATCH api/users/:id - update user profile`
* `DELETE api/users/:id - delete account`

## locations
* `GET api/locations - read all locations with limited details i.e. address and rating`
* `GET api/locations/:id - read a single location with full details`
* `GET api/users/:id/locations - read all user's locations, either hosting or with reservation`
* `POST api/locations - add new location`
* `PATCH api/locations/:id - update location`
* `DELETE api/locations/:id - delete location`

## amenities
* `GET api/amenities - read list of unique amenities`
* `POST api/amenities - create a new anemone`
* `PATCH api/amenities/:id - update an amenity`
* `DELETE api/amenities/:id - delete an amenity`

## reservations
* `GET api/users/:id/reservations - read user's reservations`
* `GET api/locations/:id/reservations - read location's reservations`
* `DELETE api/reservations/:id - delete reservation`

## reviews
* `GET api/locations/:id/reviews - read reviews for location`
* `GET api/users/:id/reviews - read authored reviews`
* `POST api/reviews - post a review`
* `PATCH api/reviews/:id - update a review`
* `DELETE api/reviews/:id - delete a review`