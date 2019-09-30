# Database Schema

# users

column name|data type|details
--- | --- | ---
id| integer| not null, primary key
nickname| string| not null
email| string| not null, indexed, unique
session_token| string| not null, indexed, unique
password_digest| string| not null
first_name| string| not null
last_name| string| not null
phone_number| integer| not null
home_city_id| string| not null, foreign key
subscribed| boolean| not null
is_host| boolean| not null
created_at| datetime| not null
updated_at| datetime| not null

 * index on `email, unique: true`
 * index on `session_token, unique: true`
 * `home_city_id` references `cities`

# cities

column name|data type|details
--- | --- | ---
id| integer| not null, primary key
name| string | not null, unique
created_at| datetime| not null
updated_at| datetime| not null
 


# coffee times

column name|data type|details
--- | --- | ---
id| integer| not null, primary key
host_id| integer| not null, foreign key
city| integer| not null, foreign key
location| string| not null
date| string| not null
start_time| integer| not null
available_seats| integer| not null
created_at| datetime| not null
updated_at| datetime| not null

# hosts

column name|data type|details
--- | --- | ---
id|
user_id|
facebook_account|
intro|
story|
topics|
created_at| datetime| not null
updated_at| datetime| not null

# wait lists

column name|data type|details
--- | --- | ---
id|
priority|
coffee_schedule|
created_at| datetime| not null
updated_at| datetime| not null

# coffee schedule

column name|data type|details
--- | --- | ---
id|
user_id|
coffee_times|
created_at| datetime| not null
updated_at| datetime| not null
