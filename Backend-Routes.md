# Backend Routes
## HTML

 * `GET /` `root#root`

## API Endpoints

###  `users`

 * `GET /api/users/:id ` -returns user information and coffee_times user is scheduled for
 * `POST /api/users` -sign up
 * `PATCH /api/users/:user_id` - edit user
 * `DELETE /api/users/:user_id` -remove user

### `session`

 * `POST /api/session` -log in
 * `DELETE /api/session` -log out

### `coffee times`

 * `GET /api/coffee_times/` -returns coffee times for the month
 * `GET /api/coffee_times/:id` -return a coffee time
 * `POST /api/coffee_times` -create a new coffee time
 * `PATCH /api/coffee_times/:id/` -edit a coffee time
 * `DELETE /api/coffee_times/:id` -delete a coffee time

### `hosts`

 * `GET /api/hosts/` -return hosts
 * `POST /api/hosts/` -create a new host
 * `GET /api/hosts/:host_id` -return host
 * `PATCH /api/hosts/:host_id` -edit host
 * `DELETE /api/hosts/:host_id` -remove user
