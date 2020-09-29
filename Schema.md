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

bonus 'ratings' column will be added and indexed in MVP bonus: User profiles.

## locations

| column      | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, primary key          |
| description | text     |                                |
| address     | string   | not null, indexed              |
| types       | string   | not null                       |
| longitude   | float    | not null                       |
| latitude    | float    | not null                       |
| price       | float    | not null, indexed              |
| capacity    | integer  | not null, indexed              |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

associated with user via host_id (host has many locations). Column
'types' refers to style of camping i.e. tent, glamping, RV site, and will be selected upon creation via dropdown. One location can contain multiple types of camping; each keyword will be separated by a space in the string.
Indexes added to every column that will be a search filter. host_id column will be added for MVP Bonus: Auth

## photos

| column      | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, primary key          |
| url         | string   | not null                       |
| location_id | integer  | not null, indexed, foreign key |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

belongs to location

## amenities

| column      | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, unique, primary key  |
| type        | string   | not null, indexed              |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

belongs to location
amenities model will have a class method returning all unique types
when creating/editing location, hosts can pick amenities from this list or add a new one

## amenities on locations join table

| column      | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | int      | not null, unique, primary key  |
| location_id | int      | not null, indexed, foreign key |
| amenity_id  | int      | not null, indexed, foreign key |
| note        | string   |                                |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

index for uniqueness of amenity_id in the scope of location_id: only one of an amenity type per location.
Belongs to location and amenities
'notes' column is for hosts to add nuance to their amenities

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
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

belongs to location and guest.
'confirmed' boolean column will be added during MVP Bonus: Hosting

## reviews

| column         | datatype | details                        |
|----------------|----------|--------------------------------|
| id             | int      | not null, unique, primary key  |
| visitor_id     | int      | not null, indexed, foreign key |
| location_id    | int      | not null, indexed, foreign key |
| visit_date     | datetime | not null                       |
| rating         | int      | not null, indexed              |
| title          | string   |                                |
| body           | string   |                                |
| created_at     | datetime | not null                       |
| updated_at     | datetime | not null                       |

index with uniqueness verification on visitor id within the scope of visit date;
user can only submit one review for reservation

### Bonus
user profiles,
messages