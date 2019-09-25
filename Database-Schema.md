Users

| column name     | data type | constraints      |
|-----------------|-----------|------------------|
| id              | integer   | not null, unique |
| username        | string    | not null, unique |
| email           | string    | not null, unique |
| photo           | string    | none             |
| password_digest | string    | not null         |
| session_token   | string    | not null         |
| created_at      | datetime  | not null         |

Vendors

| column name | data type | constraints                    |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| cuisine     | string    | not null                       |
| menu        | string    | not null                       |
| location_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

Neighborhoods

| column name | data type | constraints           |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |