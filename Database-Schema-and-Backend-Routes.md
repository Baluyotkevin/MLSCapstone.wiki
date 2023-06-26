# Database Schema

![Screenshot 2023-06-13 at 9 05 12 AM](https://github.com/Baluyotkevin/MLSCapstone/assets/26803421/c9c56c1d-0934-4993-8a17-d25faf25ec1e)



# Backend Routes

## User 
### GET /api/users/

* Returns the information for all users
### GET /api/users/:id

* Returns the information for one user

## Sessions
### GET /api/auth/

* Returns the information for the logged in user
### POST /api/auth/signup

* Signs a new user up
### POST /api/auth/login

* Edits user Image, first name, and last name
### PUT /api/auth/:id/current

* Logs in a user
### DELETE /api/auth/

* Logs out a user

## Posts
 ### GET /api/posts/

* Returns the information for all posts
 ### POST /api/posts/

* Creates a new post
 ### GET /api/posts/:id

* Returns the information for one post
### PUT /api/posts/:id

* Edits the information for one post
### DELETE /api/posts/:id

* Deletes a post
### POST /api/posts/:id/comments/

* Creates a new comment for a specific post


## Comments

### GET /api/comments/
* Gets all comments

### PUT /api/comments/:id

* Edits a comment
### DELETE /api/comments/:id

Deletes a comment

## Messaging 

### GET /api/messages/

* Returns the information for all messages
### POST /api/messages/

* Creates a new message
### GET /api/messages/:id

* Returns the information for one messages
### PUT /api/messages/:id

* Edits the information for one messages
### DELETE /api/messages/:id


