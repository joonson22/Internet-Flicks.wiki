# Database Schema
## users
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true 

## movies
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|title|string|not null, indexed|
|genre|string|not null|
|body|string|not null|
|year|integer|not null|
|length|integer|not null|
|rating|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on title


## myList
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## myListItem
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|list_id|integer|not null|
|movie_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## likes
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null|
|movie_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

