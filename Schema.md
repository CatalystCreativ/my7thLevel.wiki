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

## `seventh_level`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `phrase`           | string    |                   |
| `core1`           | text    |                   |    
| `core2`           | text    |                   |          
| `core3`           | text    |                   |                              
| `core4`           | text    |                   |
| `core5`           | text    |                   |
| `action1`         | text    |                   |
| `question1`       | text    |                   |
| `goal1`           | text    |                   |
| `action2`         | text    |                   |
| `question2`       | text    |                   |
| `goal2`           | text    |                   |
| `action3`         | text    |                   |
| `question3`       | text    |                   |
| `goal3`           | text    |                   |
| `action4`         | text    |                   |
| `question4`       | text    |                   |
| `goal4`           | text    |                   |
| `action5`         | text    |                   |
| `question5`       | text    |                   |
| `goal5`           | text    |                   |
| `action6`         | text    |                   |
| `question6`       | text    |                   |
| `goal6`           | text    |                   |
| `action7`         | text    |                   |
| `question7`       | text    |                   |
| `goal7`           | text    |                   |
| `user_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `user_id` references `users`
+ index on `user_id`
