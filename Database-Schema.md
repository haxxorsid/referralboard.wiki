## Schema
We are using `app` schema in a Postgres database to keep our objects.

## Tables

### Users
Name: `users`
| Key | Column Name            | Type            | Constraint Name | References (if a FK)? |
|-----|------------------------|-----------------|-----------------|-----------------------|
| PK  | user_id                | bigint sequence | users_pkey      |                       |
|     | first_name             | text            |                 |                       |
|     | last_name              | text            |                 |                       |
|     | current_location       | text            |                 |                       |
|     | current_company_id     | bigint          |                 |                       |
|     | current_company_name   | text            |                 |                       |
|     | current_position       | text            |                 |                       |
|     | school                 | text            |                 |                       |
|     | years_of_experience_id | bigint          |                 |                       |
| UQ  | email                  | text            | uq_users_email  |                       |
|     | password_hash          | text            |                 |                       |