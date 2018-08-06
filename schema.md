# Database Schema

## **users**


| `column name`       | data type          | details |
| ------------- |:-------------:| -----:|
| id    | integer| not null, primary key |
| name     | string     |  not null, indexed |
| email | string     |    not null, indexed, unique|
| password_digest | string   |    not null|
| session_token | string     |    not null, indexed, unique|
| created_at| datetime   |    not null|
| updated_at | datetime     |    not null|

## profile

| column name      | data type          | details |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key|
| user_id     | integer     |   not null, unique, foreign key [with profile_id]|
| img_url | string     |    not null|
| user_catchphrase | string      |    not null |
| user_description | string      |    not null |
| created_at| datetime   |    not null|
| updated_at | datetime     |    not null|

## events

| column name       | data type        | details  |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key, indexed |
| user_id   | integer      |   not null, foreign key |
| category_id | integer     |    not null, foreign key |
| date_time | datetime      |    not null |
| address  | string     |   not null |
| city| string     |    not null |
| country  | string     |   not null|
| description| string      |    not null |
| num_of_members| integer      |    not null |
| created_at| datetime   |    not null|
| updated_at | datetime     |    not null|

## joined_events

| column name       | data type        | details  |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key, indexed |
| user_id   | integer      |   not null, foreign key |
| event_id | integer      |    not null, foreign key |
| created_at| datetime   |    not null|
| updated_at | datetime     |    not null|

## hosted_events

| column name       | data type        | details  |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key, indexed |
| user_id   | integer      |   not null, foreign key |
| event_id | integer      |    not null, foreign key |
| created_at| datetime   |    not null|
| updated_at | datetime     |    not null|

## categories

| column name       | data type        | details  |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key, indexed |
| name  | string      |   not null|

## event_category

| column name       | data type        | details  |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key, indexed |
| category_id | integer      |   not null, foreign key |
| event_id | integer      |   not null, foreign key |


## cities
| column name       | data type        | details  |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key, indexed |
| name  | string     |   not null|
