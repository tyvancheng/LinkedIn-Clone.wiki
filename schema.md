# Schema

## **`users`**

Column Name | Data Type | Constraints
-- | -- | --
`id` | integer |  not null, indexed, primary key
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

## **`likes`**

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
user_id | bigint | not null, indexed, foreign key
post_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* `user_id` foreign_key to `users`
* `post_id` foreign_key to `posts`
* index on `[:user_id, :post_id], unique: true`
* `belongs_to post`
* `belongs_to user`

## **`network`**

column name | data type | details
-- | -- | --
id | integer | not null, foreign key
user_id | bigint | not null, foreign key

* `user_id` foreign_key to `users`
* `belongs_to user`

# Bonus Feature

## **`comments`**

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
user_id | bigint | not null, foreign key
post_id | integer | not null, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* `user_id` foreign_key to `users`
* `post_id` foreign_key to `posts`
* `belongs_to post`
* `belongs_to user`


