# Users 

| Column Name | Date Type | Detail | 
|-|-|-|
|`id`|integer|not null, primary key|
|`email`|string|not null, indexed, unique|
|`full_name`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

# Stories
| Column Name | Date Type | Detail | 
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`body`|string|not null|
|`author_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`
 
# Responses 
| Column Name | Date Type | Detail | 
|-|-|-|
|`id`|integer|not null, primary key|
|`body`|string|not null|
|`author_id`|integer|not null, indexed, foreign key|
|`respondable_id`|integer|not null, indexed, foreign key|
|`respondable_type`|string|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`

# Follows
| Column Name | Date Type | Detail | 
|-|-|-|
|`id`|integer|not null, primary key|
|`follower_id`|integer|not null, indexed, unique|
|`followee_id`|integer|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `follower_id` and `followee_id` reference `users`

# Claps
| Column Name | Date Type | Detail | 
|-|-|-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, unique, foreign key|
|`respondable_id`|integer|not null, indexed, foreign key|
|`respondable_type`|string|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`
* `story_id` references `stories`

    