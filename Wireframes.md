# Splash Page:
[Will be modeled from the instagram splash page]

![splash](https://user-images.githubusercontent.com/95456194/172022416-0dd1c47a-1442-441f-b153-23a693693729.png)

# Create new Riff:
[Will be modeled after the create post from Instagram]

![postriff](https://user-images.githubusercontent.com/95456194/172022426-ff261736-e0c1-47e2-856c-9aff9995faa6.png)

# View Riffs:
[Will be modeled after the following feed from Instagram, as project fills out it will be a following feed]

![viewriff](https://user-images.githubusercontent.com/95456194/172022430-3350f2a7-5ab1-4573-aba3-bbe224895111.png)

# User Page:
[Additional feature, will be modeled after the user profile page from Instagram]

![userprof](https://user-images.githubusercontent.com/95456194/172022436-a8dd438e-b2e1-4896-835f-6c5265ecdd1c.png)

## Front-end Routes:

### Splash/Home Page

`GET /`

### Auth/Users
Users can sign up, log in, or log in as a demo user

* `GET /signup`
* `GET /login`
* `GET /users/:userId/account`: optional feature for editing a username

### Riffs

* `GET /riffs`: get a list of all the riffs on the app
* `GET /riffs/:riffId`: view a specific riff

### Likes
[Additional Feature after 2 CRUD are completed]

* `GET /users/:userId/likes`: returns all the liked riffs by a specific user

### Following & Feed
[Additional Feature after 2 CRUD are completed]

* `GET /users/:userId/following`: returns a list of the current users followed user's riffs