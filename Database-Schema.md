## Users

| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
|username     | string    | not null, unique, indexed |
|session token| string    | not null, unique, indexed | 
|password digest|string|not null|
|email|string|not null, unique, indexed |
|img url| string | not null|
|created at| datetime | not null |
|updated at | datetime| not null |
* index on `username, unique: true`
* index on `session_token, unique: true`

## Questions
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| category_id | integer | foreign key, not null, indexed |
| title | string | not null |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |
* `user_id` references to `Users`
* `category_id` references to `Categories`
* index on `user_id`
* index on `category_id`
## Answers
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| question_id | integer | foreign key, not null, indexed |
| category_id | integer | foreign key, not null, indexed |
| title | string | not null |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |
* `user_id` references to `Users`
* `question_id` references to `Questions`
* `category_id` references to `Categories`
* index on `user_id`
* index on `question_id`
* index on `category_id`


## Votes
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| vote_type | integer | not null |
| user_id | integer | foreign key, not null, indexed |
| question_id | integer | foreign key, not null, indexed |
| answer_id | integer | foreign key, not null, indexed |
|created at| datetime | not null |
|updated at | datetime| not null |


* `user_id` references to `Users`
* `question_id` references to `Questions`
* `answer_id` references to `Answers`
* index on `user_id`
* index on `question_id`
* index on `answer_id`


## Comments
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| answer_id | integer | foreign key, not null, indexed |
| question_id | integer | foreign key, not null, indexed |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |

* `user_id` references to `Users`
* `question_id` references to `Questions`
* `answer_id` references to `Answers`
* index on `user_id`
* index on `question_id`
* index on `answer_id`