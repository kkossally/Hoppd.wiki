[Home](https://github.com/kkossally/Hoppd/wiki/Home)

### Users

| column name     | data type | constraints      |
|-----------------|-----------|------------------|
| id              | integer   | not null, unique |
| username        | string    | not null, unique |
| email           | string    | not null, unique |
| imageURL        | string    | optional         |
| password_digest | string    | not null         |
| session_token   | string    | not null, unique |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

* index on username
* index on email
* index on session_token

### Beers

| column name | data type | constraints                    |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| style       | string    | not null                       |
| ABV         | float     | not null                       |
| IBU         | integer   | not null                       |
| description | text      | not null                       |
| imageURL    | string    | optional                       |
| brewery_id  | integer   | not null, foreign key          |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on brewery_id

### Breweries

| column name | data type | constraints           |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| type        | string    | not null              |
| location_id | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* location_id references locations

### Checkins

| column name | data type | constraints           |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | string    | optional              |
| rating      | float     | not null, range .25-5 |
| imageURL    | string    | optional              |
| author_id   | integer   | not null, foreign key |
| beer_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on author_id, which references users
* index on beer_id, which references beers

### Locations

| column name | data type | constraints           |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |