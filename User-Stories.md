## **Sign up**

As a new user, I should be able to clearly see a “Sign Up” button which leads to either a separate sign up page or modal.


On the sign up page:
* Should contain styled fields for preferred username, email, display name, and password.
* Successful signup should automatically log a user in and redirect to the homepage, where the user will see their workspace(s).
* Unsuccessful signup should render descriptive error messages on the form that inform the user how to fix the errors.
* Upon successful sign up and subsequent login, the user should no longer see the “Sign Up” button.
* There should be an option on the form to continue as a Demo User.
***

## **Login**

As an existing user that is currently signed out, I should be able to clearly see a “Login” button which leads to either a separate login page or modal.
On the login page:
* Should contain styled fields for login email and password.
* Successful login should redirect to the home page, where the user should see their workspace(s).
* Unsuccessful login should render descriptive errors on the form that clearly informs the user how to fix their errors.
* Upon successful login, the user should no longer see the “Login” button.
* There should be an option on the form to continue as a Demo User.
***
## **Logout**

A signed in user should clearly see a Logout button which prompts a warning if the user really wants to logout.
* The button should not be visible to non-logged-in users.
***
## **Full Feature: Direct Messages**


Within the app, the user should see a “Direct Messages” panel. Within this panel, the user should be able to:
* CREATE new direct messages to send to other users. 
* READ messages.
* UPDATE one’s own messages, but not those of others.
* DELETE one’s own messages, but not those of others.
***
## **Full Feature: Group Direct Messages**

The app should be able to maintain direct message functionality when there are multiple recipients of a message.
* CREATE new direct messages to send to other users.
* READ messages.
* UPDATE one’s own messages, but not those of others.
* DELETE one’s own messages, but not those of others.
***
## **Partial Feature: Channels**

The app should clearly display channels above a user’s direct messages. A user should be able to:
* CREATE messages within a channel
* READ the contents of a channel
***
## **Partial Feature: Workspaces**

The app should immediately prompt the user on the workspaces that they are currently in. A user should be able to:
* READ the workspaces that they are currently in and be able to join them
* CREATE a workspace that contains its own channels and members