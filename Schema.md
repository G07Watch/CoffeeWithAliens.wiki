# Database Schema

# users

column name|data type|details
--- | --- | ---
id| integer| not null, primary key
nickname| string| not null, unique
email| string| not null, indexed, unique
session_token| string| not null, indexed, unique
password_digest| string| not null
first_name| string| not null
last_name| string| not null
phone_number| integer| not null
home_city_id| string| not null
subscribed| boolean| not null
is_host| boolean| not null
created_at| datetime| not null
updated_at| datetime| not null

# cities

column name|data type|details
--- | --- | ---
name| string | not null, unique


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


# hosts

column name|data type|details
--- | --- | ---
id|
user_id|
facebook_account|
intro|
story|
topics|

# wait lists

column name|data type|details
--- | --- | ---
id|
priority|
coffee_schedule|

# coffee schedule

column name|data type|details
--- | --- | ---
id|
user_id|
coffee_times
