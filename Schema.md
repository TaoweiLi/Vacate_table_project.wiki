# Database Schema

## <code>users</code>
| Column name                | Data type   | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>first_name</code>     | string      | not null                       |
|<code>first_name</code>     | string      | not null                       |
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
- `has_many` `saved_restaurants`
- `has_many` `commented_restaurants`