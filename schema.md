## Schema Proposal
### `users`
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|username|string|not null, unique, indexed|
|password_digest|string|not null|
|session_token|string|not null, unique, indexed|
|img_url|string|not null|

### `songs`
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|title|string|not null, indexed|
|album_id|integer|Foreign Key, not null|
|song_url|string|not null|
|duration|integer|not null|
|year|integer|not null|
|genre_id|integer|Foreign Key, not null|
* `album_id` is a foreign key that references the `albums` table
* each song `belongs_to` an `album`

### `albums`
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|title|string|not null, indexed|
|artist_id|integer|Foreign Key, not null|
|img_url|string|not null|
|year|integer|not null|
* `artist_id` is a foreign key that references the `artists` table
* each album `belongs_to` an `artist`
* each album `has_many` songs

### `artists`
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|name|string|not null, indexed|
|img_url|string|not null|
|about|text|not null|


### `playlists`
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|title|string|not null, indexed|
|creator_id|integer|Foreign Key, not null|
* `creator_id` is a foreign key that references the `users` table

### `playlist_songs`
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|playlist_id|integer|Foreign Key, not null|
|song_id|integer|Foreign Key, not null|
* this is a join table that keeps track of which songs are in a playlist
* `playlist_id` is a foreign key that references the `playlists` table
* `song_id` is a foreign key that references the `songs` table

### `playlist_followers`
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|playlist_id|integer|Foreign Key, not null|
|user_id|integer|Foreign Key, not null|
* `playlist_id` is a foreign key that references the `playlists` table
* `user_id` is a foreign key that references the `users` table

### `added_music`
***
| **Column Name** | **Data Type** | **Details** |
|:---:|:---:|:---:|
|id|integer|Primary Key, not null|
|user_id|integer|Foreign Key, not null|
|song_id|integer|Foreign Key, not null|
* `added_music` is a join table that is for when a User adds music from the entire Audify collection of music to their library.
* `user_id` is a foreign key that references the `users` table
* `song_id` is a foreign key that references the `songs` table







