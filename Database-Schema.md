## Schema
We are using `app` schema in a Postgres database to keep our objects.

## Tables

### Companies
Name: `companies`
| Key | Column Name            | Type            | Constraint Name     | References (if a FK)? |
|-----|------------------------|-----------------|---------------------|-----------------------|
| PK  | companies_id           | bigint sequence | companies_pkey      |                       |
|     | name                   | text            |                     |                       |
|     | domain                 | text            |                     |                       |

### Years of experiences
Name: `years_of_experiences`
| Key | Column Name                  | Type            | Constraint Name               | References (if a FK)? |
|-----|------------------------------|-----------------|-------------------------------|-----------------------|
| PK  | years_of_experience_id       | bigint sequence | years_of_experiences_pkey      |                       |
|     | description                  | text            |                               |                       |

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

### Posts
Name: `posts`
| Key | Column Name       | Type            | Constraint Name | References (if a FK)? |
|-----|-------------------|-----------------|-----------------|-----------------------|
| PK  | post_id           | bigint sequence | posts_pkey      |                       |
|     | user_id           | text            |                 |                       |
|     | target_company_id | bigint          |                 |                       |
|     | target_position   | text            |                 |                       |
|     | message           | text            |                 |                       |
|     | resume            | text            |                 |                       |
|     | job link          | text            |                 |                       |
|     | created_at        | text            |                 |                       |