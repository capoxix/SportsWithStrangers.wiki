# Database Schema

## `users`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id `   | integer| not null, primary key |
| `name`     | string     |  not null, indexed |
| `email` | string     |    not null, indexed, unique|
| `password_digest` | string   |    not null|
| `session_token` | string     |    not null, indexed, unique|
| `user_catchphrase` | string      |     |
| `user_description` | string      |     |
| `created_at`| datetime   |    not null|
| `updated_at` | datetime     |    not null|
* index on name
* index on email, unique: true
* index on session_token, unique: true

## `events`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key, indexed |
| `user_id`   | integer      |   not null, foreign key, indexed |
| `date_time` | datetime      |    not null |
| `address`  | string     |   not null |
| `city`| string     |    not null |
| `country`  | string     |   not null|
| `description`| string      |    not null |
| `num_of_members`| integer      |    not null |
| `created_at`| datetime   |    not null|
| `updated_at` | datetime     |    not null|
* index on id
* index on user_id
* user_id references users

## `joined_events`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id `   | integer | not null, primary key, indexed |
| `user_id`   | integer      |   not null, foreign key |
| `event_id` | integer      |    not null, foreign key |
| `created_at`| datetime   |    not null|
| `updated_at` | datetime     |    not null|
* index on id
* user_id references users
* event_id references events

## `hosted_events`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key, indexed |
| `user_id`   | integer      |   not null, foreign key |
|` event_id `| integer      |    not null, foreign key |
| `created_at`| datetime   |    not null|
| `updated_at` | datetime     |    not null|
* index on id
* user_id references users
* event_id references events

## `categories`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key, indexed |
| `name`  | string      |   not null|
* index on id

## `event_category`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key, indexed |
| `category_id` | integer      |   not null, foreign key |
| `event_id` | integer      |   not null, foreign key |
* category_id references categories
* event_id references events


## `cities`
| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key, indexed |
| `name`  | string     |   not null|
