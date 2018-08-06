# Backend Routes

## HTML
 * GET /  - StaticPagesController#root

## API Endpoints

### users
  * GET /api/users/:id - returns the user profile
  * PATCH /api/users/:id - edit user profile
  * POST /api/users - sign up

### session
  * POST /api/session - log in
  * DELETE /api/session - log out

### events
  * GET /api/events - returns relevant events (filtered by city/category)
  * GET /api/events/:id - returns the event show page
  * POST /api/events - create an event
  * DELETE /api/events/:id - remove an event
  * PATCH /api/events/:id - edit an event

### join_events
  * GET /api/users/:user_id/join_events - returns joined event
  * POST /api/events/:event_id/join_events - join an event
  * DELETE /api/events/:event_id/join_events - unjoin an event

### host_events
  * GET /api/users/:user_id/host_events - returns hosted events
