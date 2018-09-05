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
