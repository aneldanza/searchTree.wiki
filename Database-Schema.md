## Users

| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
|username     | string    | not null, unique, indexed |
|session token| string    | not null, unique, indexed | 
|password digest|string|not null|
|email|string|not null, unique, indexed |
|created at| datetime | not null |
|updated at | datetime| not null |
* index on `username, unique: true`
* index on `session_token, unique: true`

## Tags
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| category | string | not null, indexed |


## Taggings
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| tag_id | integer | foreign key, indexed | 
| question_id | integer | foreign key, indexed |
* `question_id` references to `Qustions`
* `tag_id` references to `Tags`
* index on `question_id`
* index on `tag_id`

## Posts
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| type | string | not null |

## Questions
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| post_id | integer | foreign key, not null, indexed |
| title | string | not null |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |

* `user_id` references to `Users`
* `post_id` references to `Posts`
* index on `user_id`
* index on `post_id`


## Answers
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| post_id | integer | foreign key, not null, indexed |
| question_id | integer | foreign key, not null, indexed |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |
* `user_id` references to `Users`
* `question_id` references to `Questions`
* `post_id` references to `Posts`
* index on `user_id`
* index on `question_id`
* index on `post_id`


## Votes
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| vote_type | integer | not null |
| post_id | integer | foreign key, not null, indexed |
|created at| datetime | not null |
|updated at | datetime| not null |

* `user_id` references to `Users`
* `post_id` references to `Posts`
* index on `user_id`
* index on `post_id`

## Comments
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| post_id | integer | foreign key, not null, indexed |
| target_id | integer | foreign key, not null, indexed |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |

* `user_id` references to `Users`
* `post_id` references to `Posts`
* `target_id` references to `Posts`
* index on `user_id`
* index on `post_id`
* index on `target_id`
