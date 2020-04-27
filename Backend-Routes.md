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

## groups
* `GET api/groups` - view all meetings
* `POST api/groups/:id` - create a meetings
* `PATCH /api/groups/:id` - edit a meeting details
* `DELETE /api/groups/:id` - remove a meeting

## groupings
* `POST /api/groups/:group_id/groupees` - join a meeting
* `DELETE /api/groups/:group_id/groupees` - drop a meeting

## events
* `GET api/events` - view all meetings
* `POST api/event/:id` - create a meetings
* `PATCH /api/event/:id` - edit a meeting details
* `DELETE /api/event/:id` - remove a meeting

## attendances
* `POST /api/events/:events_id/attendees` - join a meeting
* `DELETE /api/events/:events_id/attendees` - drop a meeting
