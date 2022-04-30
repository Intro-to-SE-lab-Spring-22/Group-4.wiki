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

Acceptance Testing:
* Enter a username
* Enter a first and last name
* Enter a password
* An account is successfully created and can log in, however the site crashes and must be refreshed


### User Story 2: Account Security

As a user I would like login to be secure so that if the login information is not in the database it does not allow access.                                             
* Feature Type: Core                                                                                                                          
* Priority: High                                                                                                                              
* Risk: High                                                                                                                               
* Story Points: 8

User Sub stories:
* The website should not allow access with an incorrect username or password

Task Breakdown:
* Implement an effective Authentication Authorization Accounting method

Acceptance Testing:
* Enter a username and password combination that should not be in the database
* The website successfully restricts access to random username and password combinations that are not in the database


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

Acceptance Testing:
* Enter a username that should be in the database
* Enter the correct password for the username
* The website successfully lets a valid username and password access the website 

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

Acceptance Testing:
* Login using a valid username and password
* Click the logout button
* The website successfully sends the user back to the homepage with the sign up and login options

### User Story 1: Follow/Unfollow 

As a user, I would like to be able to follow and unfollow other accounts. 
* Feature Type: Core
* Priority: High
* Risk: High
* Story Points: 5

User Sub stories:
* User should be able to follow or unfollow another account at the click of a button.

Task Breakdown:
* Have option to follow/unfollow another account
* The new follower should show up on the account's list of followers or disappear if another account unfollows 

Acceptance Testing:
* Login with a valid username and password
* Go to the account of another page
* Click the follow button
* The follow feature is successful. The account shows up in the other account's follower list
* Click the unfollow button
* The unfollow feature is successful. The account disappears from the other account's follower list


### User Story 2: Make Posts

As a user, I would like to be able to make posts for my friends to see.
* Feature Type: Core
* Priority: High
* Risk: Medium
* Story Points: 5

User Sub stories:
* User should be able to make posts for everyone on friends list to see.

Task Breakdown:
* Make post that appears on people's timelines if they are friends
* Update the information in the database

Acceptance Testing:
* Login with a valid username and password
* Click the post option
* Type a message into the text box and click post
* The test is successful as the post shows up on the timeline along with the posts of other users

### User Story 3: Like !!!REMOVED!!!
Why was this feature removed?
* The team ran out of time to impliment this feature correctly. There was a half-working solution that we kept putting on the back burner and ultimately ran out of time.
* Below is what the feature was planned to do.

As a user, I would like to be able to like posts.
* Feature Type: Secondary
* Priority: Low
* Risk: Low
* Story Points: 2

User Sub stories:
* User should be able to click a like button on a post and see the like counter go up.

Task Breakdown:
* Have option to like a post
* Make sure information is updated across all accounts

### User Story 4: Comment !!!REMOVED!!!

Why was this feature removed?
* The team ran out of time to impliment this feature correctly. There was a half-working solution that we kept putting on the back burner and ultimately ran out of time.
* Below is what the feature was planned to do.

As a user, I would like to be able to comment on posts.
* Feature Type: Secondary
* Priority: Low
* Risk: Low
* Story Points: 2

User Sub stories:
* User should be able to type a comment on a post.

Task Breakdown:
* Have textbox for user to type a comment.
* Make sure information is updated across all accounts






