# Schema

## **`users`**

Column Name | Data Type | Constraints
-- | -- | --
`id` | integer | not null, indexed, primary key
`username` | string |  not null, indexed, unique
`email` | string |  not null, indexed, unique
`password_digest` | string |  not null
`session_token` | string |  not null, indexed, unique
`created_at` | datetime |  not null
`updated_at` | datetime |  not null


* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many posts`
* `has_many likes`


## **`posts`**

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
body | string | not null
author_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* `author_id` foreign_key to `users`
* index on `author_id`
* `belongs_to author`
* `has_many comments`