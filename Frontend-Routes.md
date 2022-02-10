
## `/`
### Home page
This page displays a search bar, login/signup or logout buttons, navigation bar with links to navigate the site. Once logged in, the home page will show a summary of the logged in user's information. 
* GET `/`

## `/login`
### Log in page
This page displays a log in form.
* GET `/login`
* POST `/login`

## `/sign-up`
### Sign up page
This page displays a signup form.
* GET `/sign-up`
* POST `/sign-up`

## `/users/:id`
### Logged in users can view their own dashboard or other users' profiles.  
GET `/users/:id`

## `/users/:id/edit`
### Logged in users can get the edit form for their profile and change their profile. 
GET `/users/:id/edit`
POST `/users/:id/edit`

## `/users/:id/matches`
### Logged in users can view their matches. 

## `/surveys`
### A logged in user can view the list of surveys to take. 
* GET `/surveys`

## `/surveys/:id`
### A logged in user can view the specific survey and submit their answers. 
* GET `/surveys/:id`
* POST `/surveys/:id`




