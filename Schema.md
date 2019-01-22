## users
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| username      | string      |   not null, indexed, unique |
| email | string      |    not null, indexed, unique|
| password_digest | string      |    	not null |
| session_token | string      |    not null |
| first_name | string      |    not null |
| last_name | string      |    not null |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## groups
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| title      | string      |   not null, indexed, unique |
| user_id | string      |    not null, indexed, unique|
* user_id references users
* index on user_id
## polls
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| body      | string      |   not null|
| type | string      |    not null|
| active | Boolean      |    	not null |
| group_id | integer      |    not null, indexed, foreign key |
| next_id | integer      |    not null |
| previous_id | integer      |    not null |
* group_id references groups
* previous_id references questions
* next_id references questions
* index on group_id
## choices
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| poll_id      | string      |   not null, indexed, unique |
| body | string      |    not null|
| password_digest | string      |    	not null |
| session_token | string      |    not null |
| first_name | string      |    not null |
| last_name | string      |    not null |
## responses
| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| poll_id      | string      | foreign key   |
| body | string      | not null   |
* poll_id references polls
