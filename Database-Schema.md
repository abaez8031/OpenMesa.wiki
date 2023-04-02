## `Users`

| **column name**           | **data type** | **details**               |
|---------------------------|---------------|---------------------------|
| `id`                      | bigInt        | not null, primary key     |
| `first_name`              | string        | not null                  |
| `last_name`               | string        | not null                  |
| `phone_number`            | string        | not null                  |
| `email_address`           | string        | not null, indexed, unique |
| `primary_dining_location` | string        | not null                  |
| `password_digest`         | string        | not null                  |
| `session_token`           | string        | not null, indexed, unique |
| `created_at`              | datetime      | not null                  |
| `updated_at`              | datetime      | not null                  |

## `Restaurants`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigInt        | not null, primary key     |
| `name`          | string        | not null, indexed, unique |
| `phone_number`  | string        | not null                  |
| `address`       | string        | not null                  |
| `cuisine`       | string        | not null                  |
| `description`   | text          | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

## `Reservations`

| **column name** | **data type**  | **details**           |
|-----------------|----------------|-----------------------|
| `id`            | bigInt         | not null, primary key |
| `user_id`       | references     | not null, foreign key |
| `restaurant_id` | references     | not null, foreign key |
| `time`          | datetime       | not null              |
| `created_at`    | datetime       | not null              |
| `updated_at`    | datetime       | not null              |

## `Reviews`

| **column name** | **data type**  | **details**           |
|-----------------|----------------|-----------------------|
| `id`            | bigInt         | not null, primary key |
| `user_id`       | references     | not null, foreign key |
| `restaurant_id` | references     | not null, foreign key |
| `rating`        | integer        | not null              |
| `body`          | text           | not null              |
| `created_at`    | datetime       | not null              |
| `updated_at`    | datetime       | not null              |