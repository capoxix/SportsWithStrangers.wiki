# Backend Routes

## HTML
 * `GET /` `StaticPagesController#root` - splash page

## API Endpoints

### `users`
  * `GET /api/users/:id` - returns the user profile
  * `PATCH /api/users/:id` - edit user profile (modify user_description, user_catchphrase and password)
  * `POST /api/users` - sign up

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `events`
  * `GET /api/events` - returns relevant events (filtered by city/category)
  * `GET /api/events/:id` - returns the events information
  * `POST /api/events` - creates an event
  * `DELETE /api/events/:id` - removes an event
  * `PATCH /api/events/:id` - edit an event

### `join_events`
  * `GET /api/users/:user_id/join_events` - returns joined events
  * `POST /api/events/:event_id/join_events` - join an event
  * `DELETE /api/events/:event_id/join_events` - unjoin an event

### `host_events`
  * `GET /api/users/:user_id/host_events` - returns hosted events

Note: host_events does not include a `POST` because when a user creates an event `POST /api/events`, we will also add to host_events the associated user and event id. 
