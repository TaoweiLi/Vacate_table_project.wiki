## Database Schema

## `users`
| Column name         | Data type   | Details                        |
|---------------------|-------------|--------------------------------|
|`id`                 | bigint      | not null, primary key          |
|`first_name`         | string      | not null                       |
|`last_name`          | string      | not null                       |
|`email`              | string      | not null, indexed, unique      |
|`phone_number`       | integer     | not null                       |
|`session_token`      | string      | not null, indexed, unique      |
|`password_digest`    | string      | not null                       |
|`created_at`         | datetime    | not null                       |
|`updated_at`         | datetime    | not null                       |

- index on `email`, unique: true
- index on `session_token`, unique: true
- `has_many` `reservations`
- `has_many` `reviews`

## `restaurants`
| Column name       | Data type     | Details               |
|-------------------|---------------|-----------------------|
| `id`              | bigint        | not null, primary key |
| `name`            | string        | not null, indexed     |
| `address`         | string        | not null              |
| `description`     | text          | not null              |
| `cuisine`         | string        | not null              |
| `expense`         | integer       |                       |
| `neighborhood`    | string        |                       |
| `operation_hours` | string        |                       |
| `dining_style`    | string        |                       |
| `dress_code`      | string        |                       |
| `parking_details` | string        |                       |
| `payment_options` | string        |                       |
| `website`         | string        |                       |
| `phone_number`    | integer       |                       |

- index on `name`
- `has_many` `reviews`
- `has_many` `reservations`
- 



| `restaurant_id`   | bigint        |not null, foreign key  |
| `neighborhood`    | string        |                       |
| `operation_hours` | string        |                       |
| `dining_style`    | string        |                       |
| `dress_code`      | string        |                       |
| `parking_details` | string        |                       |
| `payment_options` | string        |                       |
| `website`         | string        |                       |
| `phone_number`    | integer       |                       |
| `updated_at`      | datetime      | not null              |
| `created_at`      | datetime      | not null              |

- `belongs_to` `restaurant`

## `reviews`
| Column name       | Data type     | Details                        |
|-------------------|---------------|--------------------------------|
| `id`              | bigint        | not null, primary key          |
| `rating`          | integer       | not null                       |
| `review`          | text          | not null                       |
| `user_id`         | bigint        | not null, indexed, foreign key |
| `reservation_id ` | bigint        | not null, indexed, foreign key |
| `restaurant_id`   | bigint        | not null, indexed, foreign key |
| `updated_at`      | datetime      | not null                       |
| `created_at`      | datetime      | not null                       |

- index on `reservation_id`
- index on `user_id`
- index on `restaurant_id` 
- `belongs_to` `user`
- `belongs_to` `restaurant`
- `belongs_to` `reservation`

## `reservations`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `date`          | datetime      | not null              |
| `time`          | datetime      | not null              |
| `party_size`    | integer       | not null              |
| `restaurant_id` | bigint        | not null, foreign key |
| `user_id`       | bigint        | not null, foreign key |
| `updated_at`    | datetime      | not null              |
| `created_at`    | datetime      | not null              |

- index on `restaurant_id`
- index on `user_id`
- `belongs_to` `user`
- `belongs_to` `restaurant`



