**Database Schema**

![One-To-Ten Database Schema](https://i.ibb.co/x6THfRd/One-to-Ten-2.png)

DB diagram link: [here]

## `Users`

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| username           | string    | not null, unique      |
| hashed_password    | string    | not null              |
| email              | string    | not null, unique      |
| gender             | string    | not null              |
| dob                | date      | not null              |
| city               | string    | not null              |
| state_abbreviation | string    | not null              |

## `Profiles`

| column name   | data type | details               |
| ------------- | --------- | --------------------- |
| id            | integer   | not null, primary key |
| biography     | string    |                       |
| facebook_url  | string    |                       |
| instagram_url | string    |                       |
| snapchat_url  | string    |                       |
| tiktok_url    | string    |                       |
| twitter_url   | string    |                       |
| github_url    | string    |                       |
| user_id       | integer   | not null, unique      |

-   user_id references `Users` table

## `Preferences`

| column name       | data type | details               |
| ----------------- | --------- | --------------------- |
| id                | integer   | not null, primary key |
| prefers_men       | boolean   |                       |
| prefers_women     | boolean   |                       |
| prefers_nonbinary | boolean   |                       |
| max_distance      | string    | not null              |
| min_age           | string    | not null              |
| max_age           | string    | not null              |
| user_id           | integer   | not null, unique      |

-   user_id references `Users` table

## `Matches`

| column name         | data type | details               |
| ------------------- | --------- | --------------------- |
| id                  | integer   | not null, primary key |
| compatibility_score | numeric   | not null              |
| user_1_id           | integer   | not null              |
| user_2_id           | integer   | not null              |

-   user_1_id references `Users` table
-   user_2_id references `Users` table

## `Surveys`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| author_id   | string    | not null, unique      |

-   author_id references `Users` table

## `Questions`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| order       | integer   | not null              |
| text        | string    | not null, unique      |
| one_label   | string    | not null              |
| ten_label   | string    | not null              |
| survey_id   | integer   | not null              |

-   survey_id references `Surveys` table

## `QuestionStats`

| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | integer   | not null, primary key |
| response_count | integer   | not null              |
| average        | numeric   | not null              |
| question_id    | integer   | not null              |

-   question_id references `Questions` table

## `QuestionResponses`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| response    | numeric   | not null              |
| user_id     | integer   | not null              |
| question_id | integer   | not null              |

-   user_id references `Users` table
-   question_id references `Questions` table

## `SurveyResponses`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| survey_id   | integer   | not null              |

-   user_id references `Users` table
-   survey_id references `Surveys` table

[here]: https://dbdiagram.io/d/61f868e985022f4ee51c0fce