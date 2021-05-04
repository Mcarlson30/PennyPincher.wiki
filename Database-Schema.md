![](https://github.com/Mcarlson30/PennyPincher/blob/main/databaseSchema.png)

# `Users`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| username    | String    | not null |
| email       | String    | not null,  unique |
| hashed_password | String | not null|
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |



# `Transactions`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| user_id     | Integer   | not null, foreign key |
| amount      | Float     | not null |
| description | String    | not null |
| category_id | Integer   | not null, foreign key |
| receipt_url | String    | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `user_id` references `Users` table
  * `category_id` references `Categories` table


# `Categories`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| category    | String    | not null|
  * `user_id` references `Users` table


# `Bills`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| user_id     | Integer   | not null, foreign key |
| amount      | Float     | not null |
| name        | String    | not null |
| category_id | Integer   | not null, foreign key |
| due_date    | DateTime  | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `user_id` references `Users` table
  * `category_id` references `Categories` table
 



# `Budgets`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| name        | String    | not null |
| user_id     | Integer   | not null, foreign key |
| category_id | Integer   | not null, foreign key |
| amount      | Float     | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `user_id` references `Users` table
  * `category_id` references `Categories` table
