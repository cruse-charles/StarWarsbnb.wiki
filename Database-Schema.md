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