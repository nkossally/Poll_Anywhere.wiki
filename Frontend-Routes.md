Our components are organized as follows:

* Root
* * App
* * * NavBar
* * * 8 (main component goes here)
* * * Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
* * Splash
* /login
* * SessionForm
* /signup
* * SessionForm
* /polls
* * PollIndex
* * PollIndexItem ???
* /users/:userId
* * ProfileComponent
* * PollIndex
* * PollIndexItem
* /createpoll
* * PollForm
* /polls/:pollId
* * PollShow
* /username/polls/:pollId/edit
* * PollForm