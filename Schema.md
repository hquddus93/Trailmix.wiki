

# Users
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| email  | string | not null, indexed, unique |
| session_token | string | not null, unique  |
| password_digest  | string |  not null, unique |
| username  |  string | not null  |
| my_list_id | integer  | indexed, unique  |
* my_list_id references my_list
* index on my_list_id
* index on email


# Videos
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| title  | string | not null |
| url | string | not null, unique  |
| description  | string |  not null, unique |
| rating  | integer | not null  |
| director_id  |  string | indexed, not null  |
| year | integer | not null |
| my_list_id | integer  | indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on director_id
* index on my_list_id


# Genre 
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| name  | string | not null, unique |
| video_id | integer | indexed, not null  |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on video_id


# My_list 
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| user_id  | integer | not null, indexed, unique |
| video_id | integer | indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on [:user_id, :video_id]

# Directors 
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| video_id | integer | not null, indexed, unique |
| name  | string | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on video_id
