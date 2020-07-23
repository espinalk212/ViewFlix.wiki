# Postgres Schema
***
## `users` 

**Column Name** | **Data Type**  | **Details**
------------ | ------------- | ------------ 
`id` | `integer` | `not null, primary key` |
`username` | `string` | `not null, indexed, unique` |
`email` | `string` |`not null, indexed, unique`  |
`password_digest` | `string` | `not null` |
`session_token` | `string` | `not null, indexed, unique` |
`created_at` | `datetime` | `not null` |
`updated_at` | `datetime` | `not null` |

* has_many: playlists
* has_many: videos through: playlists

***
## `videos` 

**Column Name** | **Data Type**  | **Details**
------------ | ------------- | ------------ 
`id` | `integer` | `not null, indexed, unique` |
`title` | `string` | `not null` |
`description`| `text` | `not null` |
`genre` | `string` | `not null`, `indexed` |
`rating` | `integer` | `not null`, `indexed` |
`created_at`| `datetime` | `not null` |
`updated_at` | `datetime` | `not null` |

* has_many: playlists
* has_many: users through: playlists


***
## `playlists` 

**Column Name** | **Data Type**  | **Details**
------------ | ------------- | ------------ 
`id` | `integer` | `not null, primary key` |
`user_id` | `integer` | `not null, foreign key` |
`video_id` | `integer` | `not null, foreign key` |
`order` | `integer` | `not null` |

* belongs_to: user
* belongs_to: video


         