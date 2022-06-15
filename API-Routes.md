## Splash
This route renders the splash page. If a user is logged in, content will be visible. If a user is logged out, they will be prompted to sign up, log in, or sign in as a demo user.

* `GET /`

## Auth/Users
Users can sign up, log in, or log in as a demo user

* `GET /sign-up`
* `POST /sign-up`
* `GET /login`
* `POST /login`
* `GET /users/:userId/account`: future feature for editing a username
* `PATCH /users/:userId/account`: future feature for editing a username

## Riffs

* `GET /riffs`: get a list of all the riffs on the app
* `GET /riffs/:riffId`: future view a specific riff
* `POST /riffs/new`: creates a new riff
* `PATCH /riffs/:riffId`: edits a specific riff
* `DELETE /riffs/:riffId`: deletes a specific riff

## Comments

* `GET /comments`: returns all of the comments
* `GET /riffs/:riffId/comments`: future return for all the comments for a specific riff
* `GET /comments/:commentId`: future return the a specific comment
* `POST /riffs/:riffId/comments`: posts a new comment for a specific riff
* `PATCH /comments/:commendId`: edits a specific comment for a specific riff
* `DELETE /comments/:commendId`: deletes a specific comment for a specific riff

## Likes - Future feature
[Additional Feature after 2 CRUD are completed]

* `GET /users/:userId/likes`: returns all the liked riffs by a specific user
* `POST /riffs/:riffId/likes`: creates a like from a user to the specific riff
* `DELETE /riffs/:riffId/likes`: deletes a like from a user and the specific riff

## Following & Feed - Future feature
[Additional Feature after 2 CRUD are completed]

* `GET /users/:userId/following`: returns a list of the current users followed user's riffs
* `POST /users/:userId/following/:followingUserId`: adds the followingUserId to the current user's following list
* `DELETE /users/:userId/following/:followingUserId`: removes the followingUserId from the current user's following list

## Tags - Future feature
[Bonus Feature after first 4 features are completed]

* `GET /tags`: returns the list of tags available on the app
* `POST /tags`: adds a new tag to the database
