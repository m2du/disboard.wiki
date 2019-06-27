Database Schema
======
`users`
-----
| column name       | data type | details                   |
|:----------------- |:---------:|:------------------------- |
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `username`        | string    | not null                  |
| `tag`             | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `[username, tag], unique: true`
* index on `session_token, unique: true`

`servers`
-----
| column name          | data type | details                   |
|:-------------------- |:---------:|:------------------------- |
| `id`                 | integer   | not null, primary key     |
| `name`               | string    | not null, indexed, unique |
| `owner_id`           | integer   | not null                  |
| `default_channel_id` | integer   | not null, foreign key     |
| `created_at`         | datetime  | not null                  |
| `updated_at`         | datetime  | not null                  |

* `owner_id` references `users`
* `default_channel_id` references `channels`
* index on `name, unique: true`

`channels`
-----
| column name       | data type | details                   |
|:----------------- |:---------:|:------------------------- |
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `server_id`       | string    | not null, foreign key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `server_id` references `servers`
* index on `[server_id, name], unique: true`

`memberships`
-----
| column name       | data type | details                   |
|:----------------- |:---------:|:------------------------- |
| `id`              | integer   | not null, primary key     |
| `server_id`       | integer   | not null, foreign key     |
| `user_id`         | integer   | not null, foreign key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `server_id` references `servers`
* `user_id` references `users`
* index on `[user_id, server_id], unique: true`

`invites`
-----
| column name       | data type | details                   |
|:----------------- |:---------:|:------------------------- |
| `id`              | integer   | not null, primary key     |
| `server_id`       | integer   | not null, foreign key     |
| `url`             | string    | not null, indexed, unique |
| `expired`         | boolean   | not null, default: false  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `server_id` references `servers`
* index on `url, unique: true`