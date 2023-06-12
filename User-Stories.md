# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, phone number, city, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality

  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality.

  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

  * When I'm on either the /signup or /login pages:

    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a search bar page that also displays 3 taskers.
      * So that I can easily log out to keep my information secure.

# Posts

## Create a Post
* As a logged in user, I want to be able to post.
  * When I'm on the `/posts` page:
    * I can see all of my posts that I created.

## Viewing Posts
* As a logged in user, I want to be able to view all of the posts.
  * When I'm on the `/` page:
    * I can view all of the love stories that people clicked
      * I can click whether I wanted to see a horrible love story or a serious love story.
    * I can also click on the post to see the profiles page to view more.
    * I can also view the loves count or horribles count
    * I can also view the more posts if there are any
    * I can also view the the comments as well for that post


* As a logged out user, I want to be able to view the home page with all of the posts.
  * When I'm on the `/` page:
    * I can view most recent posts
    * I can choose what kind of love stories I would like to read 
    * Whether it may be the serious or horrible I can click to view top 3 and most favorited.

## Updating Posts

* As a logged in user, I want to be able to edit my posts by clicking an Edit button
  * When I'm on the `/posts/all` page:
    * I can click "Edit" to make permanent changes to posts I have posted.
      * So that I can change any typos.

## Delete Posts

* As a logged in user, I want to be able to delete my post by clicking a Delete button associated with the service on the `/posts/all`.
  * When I'm on the `/posts/all`  pages:
    * I can click "Delete" to permanently delete a post I have created.
    * A modal will show up to confirm the delete.

# Messages

## Create a Message
* As a logged in user, I want to be able to create a message to another user.
  * When I'm on the `/messages/all` page:
    * I can message them and they can message me back

# Read my Messages
* As a logged in user, I want to be able to read my messages.
  * When I'm on the `/messages/all` page:
    * I will be able to see all of my messages with each different user.
   
## Update a Message
* As a logged in user, I want to be able to update my messages.
  * When I'm on the `/messages/:messageId` page:
    * I can click on a button to allow me to edit the message I want edited.

## Delete a Message
* As a logged in user, I want to be able to delete my messages.
  * When I'm on the `/messages/:messageId` page:
    * I can click delete and a modal will appear so I can confirm my delete