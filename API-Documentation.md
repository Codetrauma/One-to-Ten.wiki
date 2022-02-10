# API-Routes

This web app uses the following API routes

## /users

Users can register and get authenticated. Users can update their information.

These routes utilize the Users table.

```
GET /api/users
POST /api/users
PUT /api/users/:userId
GET /api/users/:userId/surveys
GET /api/users/:userId/matches
POST /api/users/:userId/matches *
DELETE /api/users/:userID/matches *
```
* Users **POST** route creates initial matches upon first-survey completion
* Users **DELETE** route deletes users profile as well as matches

## /matches

Matches can be created between users and users can also get their matches. Matches can be updated and deleted based on a user's response to survey questions. 

These routes utilize the Users and Matches tables.

```
GET /api/matches
GET /api/matches/:userId1/:userId2
DELETE /api/matches/:userId1/:userId2 *
```
* Matches **DELETE** matches upon a user blocking another user

## /surveys

Users can get surveys, get the questions associated with that survey, and check if a specific user has responded to that survey. Users can delete their responses to a survey based on the survey id. 

These routes utilize the Users, Surveys, Questions, Survey Responses, and Question Responses tables.

```
GET /api/surveys
GET /api/surveys/:surveyId/questions
GET /api/surveys/:surveyId/users/:userId/responses
GET /api/surveys/:surveyId/users/:userId
POST /api/surveys/:surveyId/users/:userId/responses *
PUT /api/surveys/:surveyId/users/:userId/responses 
DELETE /api/surveys/:surveyId/users/:userId *
```
Survey Response **POST** route POSTS/PUTS to the QuestionStats, QuestionResponses, SurveyResponses, and Matches table
Survey Response **DELETE** route also DELETEs from the QuestionStats, SurveyResponses, and QuestionResponses tables

## /questions

Users can get questions and see if they have already answered the question. Users can also get and update the stats of a question based on the question responses. 

Note that users cannot delete individual question responses directly and must delete the entire survey response if they would like to do so.

These routes utilize the Questions, Question Responses, Question Stats, and Users tables.

```
GET /api/questions
GET /api/questions/:questionId
GET /api/questions/users
GET /api/questions/:questionId/users/:userId
GET /api/questions/:questionId/stats
PUT /api/questions/:questionId/stats
```


