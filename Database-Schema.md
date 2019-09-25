Users
| column name     | data type | constraints      |
|-----------------|-----------|------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique |
| email           | string    | not null, unique |
| photo           | string    | none             |
| password_digest | string    | not null         |
| session_token   | string    | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |
Trucks
