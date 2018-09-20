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

## Questions
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| title | string | not null |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |

* `user_id` references to `Users`
* index on `user_id`
* has_many `tags` through `taggings`
* has_many :votes as :post 
* has_many :comments as :post  


## Answers
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| question_id | integer | foreign key, not null, indexed |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |

* `user_id` references to `Users`
* `question_id` references to `Questions`
* index on `user_id`
* index on `question_id`
* has_many :votes as :post
* has_many :comments as :post  

## Votes
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign_key, not null |
| vote_type | integer | not null |
| post_id | integer | foreign key, not null, indexed |
| post_type | string | not null |
|created at| datetime | not null |
|updated at | datetime| not null |

* `user_id` references to `Users`
* belongs_to :post, polymorphic: true
* index on `user_id`
* index on `post_id`
* belongs_to :post, polymorphic: true

## Comments
| Column Name | Data Type | Details |
| ------------|---------|--------|
| id          |integer    | primary key, not null|
| user_id | integer | foreign key, not null, indexed |
| post_id | integer | foreign key, not null, indexed |
| post_type | string | not null |
| body | text | not null |
|created at| datetime | not null |
|updated at | datetime| not null |

* `user_id` references to `Users`
* index on `user_id`
* belongs_to :post, polymorphic: true
* has_many :votes as :post 