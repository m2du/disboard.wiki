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
| `created_at`         | datetime  | not null                  |
| `updated_at`         | datetime  | not null                  |

* `owner_id` references `users`
* index on `name, unique: true`

`private_servers`
-----
| column name          | data type | details                   |
|:-------------------- |:---------:|:------------------------- |
| `id`                 | integer   | not null, primary key     |
| `user1_id`           | integer   | not null, foreign key     |
| `user2_id`           | integer   | not null, foreign key     |
| `channel_id`         | integer   | not null, foreign key     |
| `created_at`         | datetime  | not null                  |
| `updated_at`         | datetime  | not null                  |

* `user1_id` references `users`
* `user2_id` references `users`
* `channel_id` references `channels`
* index on `[user1_id, user2_id], unique: true`
* index on `[user2_id, user1_id], unique: true`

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

`messages`
-----
| column name       | data type | details                   |
|:----------------- |:---------:|:------------------------- |
| `id`              | integer   | not null, primary key     |
| `body`            | string    | not null                  |
| `author_id`       | integer   | not null, foreign key     |
| `channel_id`      | integer   | not null, foreign key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `author_id` references `users`
* `channel_id` references `channels`
* index on `author_id`
* index on `channel_id`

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