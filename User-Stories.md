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

As a signed in user I should see a “Direct Messages” panel. Within this panel, I should be able to:
* Create new direct messages to send to other users. 
* Read my own and other users messages.
* Edit my own messages, but not other users messages.
* Delete my own messages, but not other users messages.
***
## **Full Feature: Group Direct Messages**

As a signed in user I should see all my group messages, within my group messages, I should be able to:
* Create my own group message with multiple users.
* Read messages from other users within my groups.
* Edit my own messages, but not other users messages.
* Delete my own messages, but not other users messages.
***
## **Partial Feature: Channels**

As a signed in user I should be able to see the channels that I am a member of, I should be able to:
* Create a new channel with a selected group of users.
* Read the messages within the channel and see a list of the users that it contains.
***
## **Partial Feature: Workspaces**

As a signed in user I should see the workspaces that I am a part of, I should be able to:
* Create a new workspace.
* Click a button that joins the workspaces that I am a part of.
* Once within the workspace, I should be able to read all of the contents within (ie. Channels, channel messages, etc.).