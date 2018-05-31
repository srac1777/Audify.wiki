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

