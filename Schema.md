# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null            |    
| `last_name`       | string    | not null             |          
| `email`           | string    | not null, indexed |                              
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `session_token, unique: true`
+ index on `email`

