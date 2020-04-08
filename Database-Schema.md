# Schema

## `users` AKA hoopers/GMs
|column name|data type|details|
|-----------|---------|-------|
|`id`       |`integer`|not null, primary key|
|`username` |`string` |not null, indexed, unique|
|`email`    |`string` |not null, indexed, unique|
|`password_digest`|`string`|not null|
|`first_name`|`string`|not null|
|`last_name`|`string`|not null|
|`session_token`  |`string` |not null, indexed, unique|
|`created_at` 	  |`datetime` |not null|
|`updated_at`     |`datetime` |not null|
* guests = `hooper`s
* `hooper`s can have many reservations

## `spots` aka Arenas
|column name|data type|details|
|-----------|---------|-------|
|`id`       |`integer`|not null, primary key|
|`name`|`string`|not null|
|`address`  |`string` |not null, indexed|
|`city`     |`string` |not null|
|`gm_id` |`integer`|not null, indexed, foreign key|
|`description`|`text` |not null|
|`price` |`integer`   |not null|
|`lag`|`float`|not null|
|`long`|`float`|not null|
|`created_at` 	  |`datetime` |not null|
|`updated_at`     |`datetime` |not null|


## `bookings` 
|column name|data type|details|
|-----------|---------|-------|
|`id`       |`integer`|not null, primary key|
|`hooper_id`  |`integer`|not null, indexed, foreign key|
|`arena_id` | `integer`|not null, indexed, foreign key|
|`date`|      `datetime`|not null|
|`start_time`|`datetime`|not null|
|`end_time`|`datetime`|not null|
|`created_at` 	  |`datetime` |not null|
|`updated_at`     |`datetime` |not null|
 

## `reviews`
|column name|data type|details|
|-----------|---------|-------|
|`id`       |`integer`|not null, primary key|
|`author_id`  |`integer`|not null, indexed, foreign key|
|`arena_id` | `integer`|not null, indexed, foreign key|
|`rating`   |`integer`|not null|
|`body`   |`text`   |not null|
|`created_at` 	  |`datetime` |not null|
|`updated_at`     |`datetime` |not null|