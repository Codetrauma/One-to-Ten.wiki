
## `/` - Homepage Page & About Page
For unauthenticated users, the homepage displays login/signup buttons in the navigation bar and a link to the About page.

Once logged in, users get redirected to their user dashboard at ``/users/:id`` and the navigation links update to those relevant to authenticated users.

```
GET /
GET /about
```

## `/login` - Login Page
This page displays a log in form.

```
GET /login
```

## `/signup` - Signup Page
This page displays a signup form.

```
GET /sign-up
```

## `/users/:id` - User Dashboard & Profiles
Logged in users can view their own dashboard or other users' profiles.

Logged in users can get the edit form for their profile and change their profile. Users can also see their public profile in preview mode. If a user tries to access another user's id path, they get sent to back to their dashboard.

Logged in users can view a list of their matches. 

```
GET /users/:id
GET /users/:id/edit
GET /users/:id/matches
```

## `/surveys` - Surveys
A logged in user can view the list of surveys to take. Users can click into a survey and answer questions related to the given survey.

```
GET `/surveys`
GET `/surveys/:id`
```



