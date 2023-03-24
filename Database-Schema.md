## `Users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigInt        | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `phone_number`    | string        | not null                  |
| `email_address`   | string        | not null, indexed, unique |
| `address`         | string        |                           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

## `Restaurants`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigInt        | not null, primary key     |
| `name`          | string        | not null                  |
| `phone_number`  | string        | not null                  |
| `address`       | string        | not null                  |
| `cuisine`       | string        | not null                  |
| `description`   | string        | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

## `Reservations`

| **column name** | **data type**  | **details**           |
|-----------------|----------------|-----------------------|
| `id`            | bigInt         | not null, primary key |
| `user`          | references     | not null, foreign key |
| `restaurant`    | references     | not null, foreign key |
| `time`          | datetime       | not null              |
| `created_at`    | datetime       | not null              |
| `updated_at`    | datetime       | not null              |

## `Reviews`

| **column name** | **data type**  | **details**           |
|-----------------|----------------|-----------------------|
| `id`            | bigInt         | not null, primary key |
| `reviewer`      | references     | not null, foreign key |
| `restaurant`    | references     | not null, foreign key |
| `rating`        | integer        | not null              |
| `body`          | text           | not null              |
| `created_at`    | datetime       | not null              |
| `updated_at`    | datetime       | not null              |