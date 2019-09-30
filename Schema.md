# Database Schema

# users

column name|data type|details
--- | --- | ---
id| integer
nickname| string
email| string
session_token| string
password_digest| string
first_name| string
last_name| string
phone_number| integer
home_city| string
subscribed| boolean
is_host| boolean

# cities

column name|data type|details
--- | --- | ---
name| string | not null, unique


# coffee times

column name|data type|details
--- | --- | ---
id|
host_id|
city|
location|
date|
start_time|
available_seats|


# hosts

column name|data type|details
--- | --- | ---


# wait lists

column name|data type|details
--- | --- | ---


# coffee schedule

column name|data type|details
--- | --- | ---

