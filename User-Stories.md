## Account Creation, Login, and Activation
* **Creation & Activation**: As an unregistered and unauthorized user, I want to be able to sign up for an account from the site's homepage.
  * On the signup page, I would like to enter my basic information, including login email and password, to create an account.
    * I would like to get logged in automatically after signing up and be redirected to a page where I can fill out a preliminary survey with some basic icebreaker questions as well as add social links to my profile.
      * So I can see how the surveys work and add ways for my matches to get in touch with me if they'd like to.
    * I need to fill out the icebreakers survey in order to activate my account and start getting matched with other users.
  * If my signup information is invalid, I would like to be informed of my validation failures and be given the form again with my valid entries repopulated. For security, the password is not repopulated.
   * This way, I don't need to refill the form data unless it is necessary.

* **Login**: As a registered but unauthorized user, I want to be able to log in to the site via a login form.
  * On the login page, I would like to enter my email and password to log in.
    * I would like to redirected to my dashboard automatically upon successful completion of the login form.
      * So I can immediately access my profile, view surveys, edit my profile, and view my matches.
  * If I enter invalid data, I would like to be informed of my validation failures and be given the form again with the email repopulated if it is correct. For security, the password is not repopulated.
    * This way, I don't need to refill the form data unless it is necessary.
  * If I log in but my account is de-activated because I am logging in for the first time or am re-activating my account after de-activating it, I will always get directed to a page that tells me I need to fill out my icebreaker survey in order to activate my account and get matches again.

* **Logout**: Once I've logged in, I want to log out a log out button on the navigation bar. While on any page of the site: I would like to be able to log out of my account and be redirected to a splash page. 
  * So that I can easily log out to keep my information secure. 

* **Authenticated Users**: If I am already authenticated and logged in, if I navigate to the root of the site, I will automatically get redirected to my dashboard. 
  * If I am not authenticated already and try to access any parts of the site that are restricted to logged in users, I will be redirected to a page that asks me to log in or sign up.

## Survey & Question Responses
As a logged in user that's created a profile, I want to be able to select a survey and reply to a few questions on that survey topic with my preferences. There should be something to denote which surveys have been completed and which have not been completed.

* **Creating Responses:** I want to be able to answer questions to a survey with a numerical answer between 1-10 and submit them in a form.
  * Once I submit a response, my match compatibility score gets calculated and updated with my most compatible users.
* **Viewing Responses:** Once I respond to a survey, I can go back to that survey page and view my responses.
  * When I respond to survey responses, it may cause my top matches and compatibility scores to update.
* **Updating Responses:** On the page with my survey results, I should also be able to update my responses.
  * When I update my survey response, it may cause my top matches and compatibility scores to update.
* **Deleting Responses:** On the page listing all surveys, I should be able to delete my responses. 
  * Once I click to delete my responses, I should see that the survey list has been updated to denote that no response exists for that given survey.

## User Matches
* **Creating Matches:** As a logged in user, once I create my user profile and my preliminary info filled out, I automatically start getting assigned matches. My default compatibility score with other users starts at 0.
* **Viewing Matches:** Once I get assigned matches, I can view my matches. The match list will display the top 15 users I am most compatible with, including their name and our shared compatibility score. 
  * I can click on the user's name to see their match profile, which displays some additional information about the user, should they choose to share social links.
  * This way, I can see my most like-minded matches and get in touch with them if I want to talk life with them.
* **Updating Matches:** My matches get updated based on my survey results compared to other users' survey results.
  * If I update my survey responses or submit a new survey response, my match compatibility with other users automatically get updated.
  * My top 15 matches may change depending on my survey responses or if they change their survey responses.
* **Deleting Matches:** My matches can be removed in two ways:
  * If I deactivate my account, I will no longer be matched with any other users and all my existing matches will be removed.
  * From the profile page of one of my matched users, I can block the match, which deletes the match from the database.

## User Profile
* **Creation**: My profile is attached to my user information and is automatically created when I sign up. I can later choose to add my social links and a short description about myself if I choose to do so.
* **Viewing/Updating**: As a logged in user, I want to be able to view my current profile information by clicking a link in my dashboard. This link will take me to an editing form that has my existing data, if it exists, filled out already.
  * This way, I can share my info with my like-minded matches and have a way to get in touch with them.
  * From the editing form, I can also click to preview how my user profile looks to other users.
* **Deactivation**: If my account is active, I can choose to deactivate my profile. Doing so will delete my existing matches, existing survey results, and preventing future new users from being able to get matched with me. My profile also gets removed so that my own match profile no longer exists.
  * That way, I will not longer receive any matches if I am not interested in using the app anymore.
  * I can log in again and fill out the icebreaker survey to re-activate my account and get new matches created.

## Bonus Features:
* **User Stats**: I can see how many survey questions I've answered and how many matches I have from my dashboard.
* **Match Profiles**: Just like how I can create a profile to share with my matches, I can also view my matches's profiles. Their profiles will include a description about themselves as well as social links, should they choose to add any. On a match's profile page, I can also see our compatibility score and block the match.

## Planned Features: 
* **Match Search**: As a logged in user with existing matches, I want to be able to search for users in my match list based off of name. That way, I can see how like-minded I am with my friends.
* **Similar Response**: When I view the profile of a match, I want to see which surveys we answered most similarly on and which ones we answered most differently on.