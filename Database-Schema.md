### Users

| column name     | data type | constraints      |
|-----------------|-----------|------------------|
| id              | integer   | not null, unique |
| username        | string    | not null, unique |
| email           | string    | not null, unique |
| photo           | string    | none             |
| password_digest | string    | not null         |
| session_token   | string    | not null, unique |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

* index on username
* index on email
* index on session_token

### Vendors

| column name | data type | constraints                    |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| cuisine     | string    | not null                       |
| menu        | string    | not null                       |
| photo       | string    | optional                       |
| location_id | integer   | not null, foreign key          |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on location_id
* location_id references neighborhoods

### Neighborhoods

| column name | data type | constraints           |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


### Checkins

| column name | data type | constraints           |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | string    | not null              |
| rating      | float     | not null, range 1-5   |
| photo       | string    | optional              |
| author_id   | integer   | not null, foreign key |
| vendor_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on author_id, which references users
* index on vendor_id, which references vendors