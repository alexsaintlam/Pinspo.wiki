## HTML
  - `GET /` `StaticPagesController#root`

## Users
  - `GET /api/users/:id` - display single user
  - `POST /api/users` - create user
  - `PATCH /api/users/:id` - update user
  - `DELETE /api/users/:id` - delete user

## Session
  - `POST /api/session` - log in
  - `DELETE /api/session` - log out

## Boards
  - `GET /api/boards` - display all boards
  - `GET /api/boards/:id` - display single board
  - `POST /api/boards` - create board
  - `PATCH /api/boards/:id` - edit board
  - `DELETE /api/boards/:id` - delete board

## Pins
  - `GET /api/pins` - display all pins
  - `GET /api/pins/:id` - display single pin
  - `POST /api/pins` - create pin
  - `PATCH /api/pins/:id` - edit pin
  - `DELETE /api/pins/:id` - delete pin

## Follows
  - `POST /api/users/:user_id/follows` - follow user
  - `DELETE /api/follow/:id` - unfollow user