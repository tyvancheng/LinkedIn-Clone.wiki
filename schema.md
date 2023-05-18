# Schema

## **`Users`**

Column Name | Data Type | Constraints
-- | -- | --
`id` | integer | not null, indexed, primary key
`username` | string |  not null, indexed, unique
`email` | string |  not null, indexed, unique
`password_digest` | string |  not null
`session_token` | string |  not null, indexed, unique
`created_at` | datetime |  not null
`updated_at` | datetime |  not null

<br class="Apple-interchange-newline" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many `posts`
* has_many `likes`