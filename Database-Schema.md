## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| user_name | varchar(50) | not null, unique  |
| email | varchar(255) | not null, unique |
| occupation | varchar(100) |   |
| hashed_password | varchar(255) | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |