# Backend Routes

## HTML
 * `GET /` `StaticPagesController#root` - splash page

## API Endpoints

### `users`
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
  * `POST /api/events/:event_id/join_events` - join an event
  * `DELETE /api/events/:event_id/join_events` - unjoin an event


Note: host_events does not include a `POST` because when a user creates an event `POST /api/events`, we will also add to host_events the associated user and event id. 
