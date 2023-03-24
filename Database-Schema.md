Database Schema

## `Users`
| **column_name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `username`        | string        | not null, unique, indexed |
| `email`           | string        | not null, unique, indexed |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique, indexed |
|                   |               |                           |


## `Listings`
| **column name** | **data type**  | **details**           |
|-----------------|----------------|-----------------------|
| `id`            | bigint         | not null, primary key |
| `title`         | string         | not null, indexed     |
| `address`       | text           | not null              |
| `description`   | text           | not null              |
| `created_at`    | datetime       | not null              |
| `updated_at`    | datetime       | not null              |

## `Reservations`
| **column name** | **data type**  | **details**                    |
|-----------------|----------------|--------------------------------|
| `id`            | bigint         | not null, primary key          |
| `listing_id`    | bigint         | not null, foreign key, indexed |
| `user_id`       | bigint         | not null, foreign key, indexed |
| `start_date`    | datetime       | not null                       |
| `end_date`      | datetime       | not null                       |
| `created_at`    | datetime       | not null                       |
| `updated_at`    | datetime       | not null                       |


## `Reviews`
| **column name** | **data type**  | **details**                    |
|-----------------|----------------|--------------------------------|
| `id`            | bigint         | not null, primary key          |
| `listing_id`    | bigint         | not null, foreign key, indexed |
| `user_id`       | bigint         | not null, foreign key, indexed |
| `cleanliness`   | integer        | not null                       |
| `check-in`      | integer        | not null                       |
| `accuracy`      | integer        | not null                       |
| `location`      | integer        | not null                       |
| `value`         | integer        | not null                       |
| `body`          | text           | not null                       |
| `created_at`    | datetime       | not null                       |
| `updated_at`    | datetime       | not null                       |
