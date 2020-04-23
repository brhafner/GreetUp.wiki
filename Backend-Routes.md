# HTML
* `GET /` `StaticPagesController#root`
***
# API Endpoints
## users
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## meeting
* `GET api/meetings` - view all meetings
* `POST api/meetings/:id` - create a meetings
* `PATCH /api/chirps/:id` - edit a meeting details
* `DELETE /api/chirps/:id` - remove a meeting

## attendances
* `POST /api/meeting/:meeting_id/attendees` - join a meeting
* `DELETE /api/meeting/:meeting_id/attendees` - drop a meeting
