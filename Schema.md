# Database Schema

## <code>users</code>
| Column name                | Data type   | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>first_name</code>     | string      | not null                       |
|<code>last_name</code>     | string      | not null                       |
|<code>email</code>          | string      | not null, indexed, unique      |
|<code>phone_number</code>   | string      | not null                       |
|<code>session_token</code>  | string      | not null, indexed, unique      |
|<code>password_digest</code>| string      | not null                       |
|<code>created_at</code>     | datetime    | not null                       |
|<code>updated_at</code>     | datetime    | not null                       |

- index on `email`, unique: true
- index on `session_token`, unique: true
- `has_many` `reservations`
- `has_many` `comments`

## `restaurants_overview`
| **column name**   | **data type** | **details**           |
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
