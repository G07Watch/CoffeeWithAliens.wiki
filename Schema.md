# Database Schema

# `users`

column name|data type|details
--- | --- | ---
`id`| integer| not null, primary key
`nickname`| string| not null
`email`| string| not null, indexed, unique
`session_token`| string| not null, indexed, unique
`password_digest`| string| not null
`first_name`| string| not null
`last_name`| string| not null
`phone_number`| integer| not null
`star_system_id`| string| not null, foreign key
`subscribed`| boolean| default: false
`is_host`| boolean| default: false
`created_at`| datetime| not null
`updated_at`| datetime| not null

 * index on `email, unique: true`
 * index on `session_token, unique: true`
 * `star_system_id` references `star_systems`

# `star systems`

column name|data type|details
--- | --- | ---
`id`| integer| not null, primary key
`name`| string | not null, unique
`created_at`| datetime| not null
`updated_at`| datetime| not null
 


# `coffee times`

column name|data type|details
--- | --- | ---
`id`| integer| not null, primary key
`host_id`| integer| not null, foreign key
`star_system`| integer| not null, foreign key
`location`| string| not null
`date`| datetime| not null
`start_time`| integer| not null
`available_seats`| integer| not null
`created_at`| datetime| not null
`updated_at`| datetime| not null

 * `host_id` references `hosts`
 * `star_system` references `star_systems`

# `hosts`

column name|data type|details
--- | --- | ---
`id`| integer| not null, primary key
`user_id`| integer| not null, foreign key
`facebook_account`| string| unique
`intro`| text| not null
`story`| text| not null
`topics`| text| not null
`created_at`| datetime| not null
`updated_at`| datetime| not null

 * `user_id` references `users`

# `wait lists`

column name|data type|details
--- | --- | ---
`id`| integer| not null, primary key
`priority`| integer| not null
`coffee_schedule_id`| integer| not null, foreign key
`created_at`| datetime| not null
`updated_at`| datetime| not null

 * `coffee_schedule_id` references `coffee schedules`

# `coffee schedules`

column name|data type|details
--- | --- | ---
`id`| integer| not null, primary key
`user_id`| integer| not null, foreign key
`coffee_time_id`| integer| not null, foreign key
`created_at`| datetime| not null
`updated_at`| datetime| not null

 * `user_id` references `users`
 * `coffee_time_id` references `coffee times`
