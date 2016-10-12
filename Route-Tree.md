# Routes

## Static Pages

### /about.html 
* page explaining our reddit

### /login.html
* page for logging in

### /signup.html
* page for registration

### /logout.html
* confirmation for logging out

## Index Page

### /
* page with every post from every user

## Users

### GET /users
* all users

### GET /users/:user
* displays all posts by individual user

### POST /users
* puts user info into the database. this would be found on the sign up page.

### PUT /users/:user
* allows users to edit their information. this option found on a user show EJS page.

### GET /users/:user/edit
* page with form for editing user information

### GET /users/:user/delete
* page with confirm button to delete individual user

### PATCH /users/:user
* action for edit user info form\

### DELETE /users/:user
* delete current user                                                                           


## Posts (prepended with users/:user)

### GET /posts
* Every post from user

### GET /posts/:post
* shows individual comments

### GET /posts/:post/edit
* edit individual post (IF IT'S YOUR POST)

### GET /posts/new
* page with form for creating user information

### GET /posts/:post/delete
* page with confirm button to delete individual user

### POST /posts/:postid
* action for new post form

### PATCH /posts/:postid
* action for edit route

### DELETE /posts
* action for delete route

## Comments (prepend users/:user/posts/:post) (AUTHENTICATED ROUTES ONLY)

### POST /comment/new
*make a comment

### POST /comment/edit
*edit a comment

### DELETEE /comment/delete
*delete a comment