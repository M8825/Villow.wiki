## `users`

| Column Name     | Data Type | Details                   |
| --------------- | --------- | ------------------------- |
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true
- has_many Listings
- has_many Favorites

## `listings`

| Column Name     | Data Type | Details                        |
| --------------- | --------- | ------------------------------ |
| id              | bigint    | not null, primary key          |
| price           | bigint    | not null                       |
| bedrooms        | bigint    | not null                       |
| bathrooms       | bigint    | not null                       |
| sqft            | bigint    | not null                       |
| address         | string    | not null                       |
| listing_type    | string    | not null                       |
| description     | text      | not null                       |
| condo           | boolean   | not null                       |
| air_cond        | string    | not null                       |
| parking         | string    |                                |
| monthly HOA fee | bigint    | not null                       |
| price/sqft      | bigint    | not null                       |
| overview        | string    | not null                       |
| views           | integer   | not null                       |
| owner_id        | bigint    | not null, indexed, foreign key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

- `owner_id` - references to `user`
- index on `owner_id`
- belongs to `owner`

## `favorites`

| Column Name   | Data Type | Details                        |
| ------------- | --------- | ------------------------------ |
| id            | bigint    | not null, primary key          |
| owner_id      | string    | not null, indexed, foreign key |
| listing_id    | string    | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

- `owner_id` - references to `user`
- `listing_id` - references to `listing`
- index on `[owner_id, listing_id], unique: true`
- belongs to `owner`
- belongs to `listing`

