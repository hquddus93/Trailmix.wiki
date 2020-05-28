

# Users
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| email  | string | not null, indexed, unique |
| previous_views_id  | integer | indexed, unique |
| session_token | string | not null, unique  |
| password_digest  | string |  not null, unique |
| username  |  string | not null  |

* index on email
* index on previous_views_id


# Videos
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| title  | string | not null |
| url | string | not null, unique  |
| description  | string |  not null, unique |
| rating  | integer | not null  |
| director_name  |  string | not null  |
| year | integer | not null |
| season_id | integer | indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
*index on season_id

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

# Shows 
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| name  | string | not null, unique |
| plot  | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

# Previous_Views 
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| video_id  | integer | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

*index on video_id


# Seasons
| column name  |  type  |  details |
|---|---|---|
| id | integer  | not null, primary key  |
| number  | integer | not null |
| show_id  | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

*index on show_id


