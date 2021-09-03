## HTML
  - `GET /` `StaticPagesController#root`

## Users
  - `GET /api/users/:id` - display users information only
  - `POST /api/users` - create user
  - `PATCH /api/users/:id` - update user

## Session
  - `POST /api/session` - log in
  - `DELETE /api/session` - log out

## Boards
  - `GET /api/boards/:id` - display single board and pins associated with it
  - `POST /api/boards` - create board
  - `PATCH /api/boards/:id` - edit board
  - `DELETE /api/boards/:id` - delete board

## Pins
  - `GET /api/pins` - display all pins on the discover feed
  - `GET /api/pins/:id` - display single pin
  - `POST /api/pins` - create pin
  - `PATCH /api/pins/:id` - edit pin
  - `DELETE /api/pins/:id` - delete pin

## Saves
  - `POST /api/users/:pin_id/saves` - save pin

## Follows
  - `POST /api/users/:user_id/follows` - follow user
  - `DELETE /api/follow/:id` - unfollow user