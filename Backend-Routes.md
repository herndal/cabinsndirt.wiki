## HTML
* `GET / - StaticPagesController#root`

## API Endpoints

## session
* `POST /api/session - log in`
* `DELETE /api/session - log out`

## users
* `POST /api/users - create an account`
* `GET /api/users/:id - read user information including reservations and reviews`

## locations
* `GET api/locations - read all locations with limited details i.e. address and rating`
* `GET api/locations/:id - read a single location with full details including reservations, reviews, and amenities`

## reservations
* `POST api/reservations - create a new reservation`
* `PATCH api/reservations - update a reservation`
* `DELETE api/reservations/:id - delete reservation`

## reviews
* `POST api/reviews - post a review`
* `PATCH api/reviews/:id - update a review`
* `DELETE api/reviews/:id - delete a review`

Bonus:
  Hosting:
    add routes for Amenities: [GET, POST, PATCH, DELETE]
    add routes for Locations: [POST, PATCH, DELETE]
    add route api/locations/:id/amenities GET to replace current /amenities GET
  Profiles:
    add routes for Users: [PATCH, DELETE]
    add params to GET and POST reviews for a User
    