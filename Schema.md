`users`
--

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, indexed |
| username | string | not null, indexed |
| password_digest | string | not null |
| session_token| string | not null, indexed, unique |


## `brands`


| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, indexed |
| name | string | not null |

## `products`

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, indexed |
| name        | string    | not null          |
| make_id | integer | not null, indexed |
| description | text | not null |
| price | float | not null, $0 < price <= $100 |