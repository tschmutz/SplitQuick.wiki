# Database Schema

## `users`

|Column Name|Data Type |Details|
|-----------|----------|-------|
|`id` |integer|primary key, not null|
| `username` |string|not null, unique, indexed|
| `email` |string|not null, unique, indexed|
| `password_token` |string|not null|
| `session_token` |string|unique, indexed|
| `created_at` |datetime|not null|
| `updated_at` |datetime|not null|




## `bills` 
|Column Name|Data Type |Details|
|-----------|----------|-------|
| `id` | integer | primary key, not null|
| `creator_id` | integer | foreign key, not null, indexed|
| `title` | string | not null|
| `description` | string | |
| `amount` | integer | not null |
| `created_at` |datetime|not null|
| `updated_at` |datetime|not null|

`creator_id` and `user_id` reference `users`

## `bill_part`
|Column Name|Data Type |Details|
|-----------|----------|-------|
|`id`| integer | primary key, not null|
| `bill_id`| integer | foreign key, not null|
|`user_id` | integer | foreign key, not null|
| `amount` | float | not null| 
| `created_at` |datetime|not null|
| `updated_at` |datetime|not null|


`user_id` reference `users` 
`bill_id` reference `bills`

## `comments`
|Column Name|Data Type |Details|
|-----------|----------|-------|
| `id` | integer | primary key, not null |
| `author_id` | integer | foreign key, not null, indexed |
| `bill_id` | integer | foreign key, not null, indexed |
| `body` | string | not null |
| `created_at` |datetime|not null|
| `updated_at` |datetime|not null|

* `author_id` references `users`

* `bill_id` references `bills`

## `friends`
|Column Name|Data Type |Details|
|-----------|----------|-------|
| `id` | integer | primary key, not null|
| `friender_id` | integer | foreign key, not null, indexed, unique|
| `friendee_id` | integer | foreign key, not null, indexed, unique|
| `status` | string | not null, active, pending or rejected |
| `created_at` |datetime|not null|
| `updated_at` |datetime|not null|

+ [ 2 column unique ] 
+ `friender_id` and `friendee_id` reference `users`