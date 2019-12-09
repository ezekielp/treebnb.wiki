## `users`

| Column | Data type | Constraints, etc. |
| ------ | --------- | ----------------- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `treehouses`

| Column | Data type | Constraints, etc. |
| ------ | --------- | ----------------- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `description` | string | not null |
| `owner_id` | integer | not null, indexed |
| `address` | string | not null, unique |
| `lat` | float | not null |
| `lng` | float | not null |
| `img_url` | string | not null |
| `price` | float | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `name`
* index on `owner_id`
* `owner_id` references `users`

## `bookings`

| Column | Data type | Constraints, etc. |
| ------ | --------- | ----------------- |
| `id` | integer | not null, primary key |
| `treehouse_id` | integer | not null, indexed |
| `guest_id` | integer | not null, indexed |
| `start_date` | datetime | not null |
| `end_date` | datetime | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `treehouse_id`
* `treehouse_id` references `treehouses`
* index on `guest_id`
* `guest_id` references `users`

## `reviews`

| Column | Data type | Constraints, etc. |
| ------ | --------- | ----------------- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `body` | string | not null |
| `rating` | integer | not null |
| `treehouse_id` | integer | not null, indexed |
| `reviewer_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `treehouse_id` references `treehouses`
* `reviewer_id` references `users`
// No need to index on `treehouse_id` or `reviewer_id` because earlier indexes do so for us.