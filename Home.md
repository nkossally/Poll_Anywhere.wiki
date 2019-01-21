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
* 1. GET /api/polls - returns polls
* 1. GET /api/polls/:id - returns single poll
* 1. POST /api/poll - creates a poll
* 1. PATCH /api/polls/:id - edit a poll
* 1. DELETE /api/polls/:id - remove a chirp
### polls
* 1. POST /api/group - creates a group
* 1. PATCH /api/groups/:id - edit a group
* 1. DELETE /api/groups/:id - remove a group
