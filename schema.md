## Schema Proposal

### Users
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|username|string|not null, unique, indexed|
|password_digest|string|not null|
|session_token|string|not null, unique, indexed|
|img_url|string|not null|

### Songs
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|title|string|not null, indexed|
|artist_id|integer|Foreign Key, not null|
|album_id|integer|Foreign Key, not null|
|duration|integer|not null|
|year|integer|not null|
|genre_id|integer|Foreign Key, not null|



