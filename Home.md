# Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### polls
* GET /api/polls - returns polls
* GET /api/polls/:id - returns single poll
* POST /api/poll - creates a poll
* PATCH /api/polls/:id - edit a poll
* DELETE /api/polls/:id - remove a chirp
### polls
* POST /api/group - creates a group
* PATCH /api/groups/:id - edit a group
* DELETE /api/groups/:id - remove a group
