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
* /username/polls
* * PollIndex
* * PollIndexItem
* /username
* * ProfileComponent
* * PollIndex
* * PollIndexItem
* /username/polls/new
* * PollForm
* /username/polls/:pollId
* * PollShow
* /username/polls/:pollId/edit
* * PollForm