## `users`
| column name     | data type     | details              |
| --------------- | ------------- | -------------        |
| id              | int           | pk, not null, unique |
| user_name       | varchar(50)   | not null, unique     |
| email           | varchar(255)  | not null, unique     |
| hashed_password | varchar(255)  | not null             |
| profile_picture | text          |                      |
| created_at      | timestamp     | not null             |
| updated_at      | timestamp     | not null             |

## `spots`
| column name | data type    | details              |
| ----------- | ------------ | -------------------- |
| id          | int          | pk, not null, unique |
| userId      | int          | not null             |
| address     | varchar(255) | not null             |
| city        | varchar(50)  | not null             |
| state       | varchar(50)  | not null             |
| country     | varchar(50)  | not null             |
| lat         | decimal      | not null             |
| lng         | decimal      | not null             |
| name        | varchar(255) | not null             |
| price       | decimal      | not null             |
| created_at  | timestamp    | not null             |
| updated_at  | timestamp    | not null             |

## `images`
| column name | data type    | details              |
| ----------- | ------------ | -------------------- |
| id          | int          | pk, not null, unique |
| spotId      | int          | not null             |
| url         | text         | not null             |
| created_at  | timestamp    | not null             |
| updated_at  | timestamp    | not null             |