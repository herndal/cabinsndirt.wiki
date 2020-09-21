## users

| column          | datatype | details                       |
|-----------------|----------|-------------------------------|
| id              | int      | not null, primary key         |
| email           | string   | not null, unique, indexed     |
| session_token   | string   | not null, indexed             |
| password_digest | string   | not null                      |
| first_name      | string   | not null                      |
| last_name       | string   | not null                      |
| zip_code        | string   | not null                      |
| bio             | text     |                               |
| created_at      | datetime | not null                      |
| updated_at      | datetime | not null                      |

## locations

| column      | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, primary key          |
| description | text     |                                |
| address     | string   | not null, indexed              |
| type        | string   | not null                       |
| longitude   | float    | not null                       |
| latitude    | float    | not null                       |
| price       | float    | not null, indexed              |
| capacity    | integer  | not null, indexed              |
| host_id     | integer  | not null, indexed, foreign key |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

associated with user via host_id (host has many locations)
'type' refers to style of camping i.e. tent, glamping, RV site, and will be selected upon creation via dropdown
indexes added to every column that will be a search filter

## amenities

| column      | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, unique, primary key  |
| type        | string   | not null, indexed              |
| note        | string   |                                |
| location_id | int      | not null, indexed, foreign key |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

belongs to location
amenities model will have a class method returning all unique types
when creating/editing location, hosts can pick amenities from this list or add a new one

## reservations

| column      | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, unique, primary key  |
| visitor_id  | int      | not null, indexed, foreign key |
| location_id | int      | not null, indexed, foreign key |
| start_date  | datetime | not null                       |
| end_date    | datetime | not null                       |
| guests      | integer  | not null                       |
| subtotal    | float    | not null                       |
| created at  | datetime | not null                       |
| updated at  | datetime | not null                       |

belongs to location and guest

## reviews

| column      | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, unique, primary key  |
| visitor_id  | int      | not null, indexed, foreign key |
| location_id | int      | not null, indexed, foreign key |
| visit_date  | datetime | not null                       |
| rating      | int      | not null                       |
| title       | string   |                                |
| description | string   |                                |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |


### Bonus
photos,
user profiles,
messages