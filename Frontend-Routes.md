
## `/`
### Home page
This page displays a search bar, login/signup or logout buttons, navigation bar with links to navigate the site. Once logged in, the home page will show a summary of the logged in user's information. 
* GET `/`

## `/users/login`
### Log in page
This page displays a log in form.
* GET `/users/login`
* POST `/users/login`

## `/users/signup`
### Sign up page
This page displays a signup form.
* GET `/users/signup`
* POST `/users/signup`

## `/users/:id`
### Logged in users can view their own and other users' profiles.  
GET `/users/:id`

## `/users/:id/profile`
### Logged in users can get the edit form for their profile and change their profile. 
GET `/users/:id/profile`
POST `/users/:id/profile`

## `/users/:id/matches`
### Logged in users can view their matches. 

## `/users/:id/surveys`
### Logged in user can view the surveys they answered. 
GET `/users/:id/surveys`

## `/surveys`
### A logged in user can view the list of surveys to take. 
* GET `/surveys`

## `/surveys/:id`
### A logged in user can view the specific survey and submit their answers. 
* GET `/surveys/:id`
* POST `/surveys/:id`




