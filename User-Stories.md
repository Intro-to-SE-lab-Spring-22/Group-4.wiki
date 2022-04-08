# Core Feature 1: Account Setup
### User Story 1: Create Account

As user one I would like to have a platform that you can create a username and password.                                                
* Feature Type: Core                                                                                                                          
* Priority: High                                                                                                                              
* Risk: High                                                                                                                               
* Story Points: 8

User Sub stories:
* User should have to option to create account just by one click from home page.

Task Breakdown:
* Make login page
* Check email and password against database
* Store new information in database

### User Story 2: Delete Account

As a user I would like a feature that lets me delete an existing account and completely leaves no trace.                                             
* Feature Type: Core                                                                                                                          
* Priority: High                                                                                                                              
* Risk: High                                                                                                                               
* Story Points: 7

User Sub stories:
* User should only have 2 steps maximum in order to delete his/her account

Task Breakdown:
* Make a delete account tab accessible from account settings
* Must confirm twice to delete account
* Account data will stay in database for set period before being erased


### User Story 3: Account Security

As a user I would like login to be secure so that if the login information is not in the database it does not allow access.                                             
* Feature Type: Core                                                                                                                          
* Priority: High                                                                                                                              
* Risk: High                                                                                                                               
* Story Points: 8

User Sub stories:
* After several unsuccessful attempts the account locks for a set period amount of time

Task Breakdown:
* Implement an effective Authentication Authorization Accounting method


# Core Feature 2: Account Access

### User Story 1: Login

As a user, I would like to be able to login to my account.
* Feature Type: Core
* Priority: High
* Risk: High
* Story Points: 7

User Sub stories:
* User should be able to have access to their account by entering their username and password that is saved in the database.

Task Breakdown:
* Make login page
* Have information check with database

### User Story 2: Logout

As a user, I would like to be able to logout of my account.
* Feature Type: Core
* Priority: High
* Risk: High
* Story Points: 7

User Sub stories:
* User should be able to logout of their account after they are done using it.
# Core Feature 3: Interaction

Task Breakdown:
* Have logout option
* Take user to the main page

### User Story 1: Send/Accept Friend Requests

As a user, I would like to be able to send and accept friend requests from people. 
* Feature Type: Core
* Priority: High
* Risk: High
* Story Points: 5

User Sub stories:
* User should be able to accept and send friend requests at the click of a button.

Task Breakdown:
* Notify user when friend request is received
* Have option to accept and decline

### User Story 2: Like Posts

As a user, I would like to be able to like friends' posts.
* Feature Type: Secondary
* Priority: Low
* Risk: High
* Story Points: 3

User Sub stories:
* User should be able to like a friend's post in one step.

Task Breakdown:
* Have an option to like post and update the database

### User Story 3: Share Posts

As a user, I would like to be able to share statuses for my friends to see.
* Feature Type: Core
* Priority: High
* Risk: High
* Story Points: 5

User Sub stories:
* User should be able to share a status and post for friends to see.

Task Breakdown:
* Add this to the database
* Allow it to be seen on the feed

### User Story 4: Edit Posts

As a user, I would like to be able to edit the posts that I make.
* Feature Type: Secondary
* Priority: Low
* Risk: Medium
* Story Points: 2

User Sub stories:
* User should be able to edit the posts that they make.

Task Breakdown:
* Make option to edit post if desired
* Update the information to the database

### User Story 5: Share Friends' Posts

As a user, I would like to be able to share the statuses that my friends post.
* Feature Type: Secondary
* Priority: Low
* Risk: Low
* Story Points: 2

User Sub stories:
* User should be able to share friends' statuses.

Task Breakdown:
* Have option to share another post by a different user
* Update the database with the new post posted on the users feed



