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

### Artists
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|name|string|not null, indexed|
|img_url|string|not null|
|about|text|not null|

### Albums
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|title|string|not null, indexed|
|artist_id|integer|Foreign Key, not null|
|img_url|string|not null|
|year|integer|not null|

### Playlists
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|title|string|not null, indexed|
|creator_id|integer|Foreign Key, not null|

### Playlist Songs
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|playlist_id|integer|Foreign Key, not null|
|song_id|integer|Foreign Key, not null|

### Playlist Followers
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|playlist_id|integer|Foreign Key, not null|
|user_id|integer|Foreign Key, not null|

### Added Music
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|user_id|integer|Foreign Key, not null|
|song_id|integer|Foreign Key, not null|

### Genres
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|name|string|not null, indexed|

### User Following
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





