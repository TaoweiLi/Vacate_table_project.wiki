# Database Schema

## <code>users</code>
| Column name         | Data type   | Details                        |
|---------------------|-------------|--------------------------------|
|`id`                 | integer     | not null, primary key          |
|`first_name`         | string      | not null                       |
|`last_name`          | string      | not null                       |
|`email`              | string      | not null, indexed, unique      |
|`phone_number`       | string      | not null                       |
|`session_token`      | string      | not null, indexed, unique      |
|`password_digest`    | string      | not null                       |
|`created_at`         | datetime    | not null                       |
|`updated_at`         | datetime    | not null                       |

- index on `email`, unique: true
- index on `session_token`, unique: true
- `has_many` `reservations`
- `has_many` `comments`

## `restaurants_overview`
| Column name       | Data type     | Details                        |
|-------------------|---------------|-----------------------|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null, indexed     |
| `address`         | string        | not null              |
| `description`     | text          | not null, limit: 280  |
| `cuisine`         | string        | not null              |
| `expense`         | integer       |                       |


## `additional_information`
| `neighborhood`    | string        |                       |
| `operation_hours` | string        |                       |
| `dining_style`    | string        |                       |
| `dress_code`      | string        |                       |
| `parking_details` | string        |                       |
| `payment_options` | string        |                       |

| `phone_number`    | integer       |                       |
| `updated_at`      | datetime      | not null              |
| `created_at`      | datetime      | not null              |

- index on `name`
- `has_many` `comments`
- `has_many` `commenters`
