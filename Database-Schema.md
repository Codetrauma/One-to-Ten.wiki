# **Database Schema**

DB diagram link: [here]

# **Database Schema**

DB diagram link: [here]

## `Roles`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| role        | string    | not null, unique      |

## `UserRoles`

| column name | data type | details          |
| ----------- | --------- | ---------------- |
| userId      | integer   | not null, unique |
| roleId      | integer   | not null         |

-   userId references `Users` table
-   roleId references `Roles` table

## `Users`

| column name    | data type  | details               |     |
| -------------- | ---------- | --------------------- | --- |
| id             | integer    | not null, primary key |     |
| userName       | string(50) | not null, unique      |     |
| hashedPassword | string     | not null              |     |
| email          | string     | not null, unique      |     |

## `Statuses`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| status      | string    | not null, unique      |

## `Matches`

| column name     | data type | details               |
| --------------- | --------- | --------------------- |
| id              | integer   | not null, primary key |
| statusId        | string    | not null, unique      |
| infoRequesterId | integer   | not null, primary key |
| infoDonorId     | integer   | not null, primary key |

-   infoRequesterId references `Users` table
-   infoDonorId references `Users` table
-   statusId references `Status` table

## `Profiles`

| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| id           | integer   | not null, primary key |
| location     | string    |                       |
| biography    | string    |                       |
| location     | string    |                       |
| biography    | string    |                       |
| imageUrl     | string    |                       |
| instagramUrl | string    |                       |
| snapchatUrl  | string    |                       |
| tiktokUrl    | string    |                       |
| twitterUrl   | string    |                       |
| githubUrl    | string    |                       |
| userId       | integer   | not null, unique      |

-   userId references `Users` table

## `Surveys`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| authorId    | string    | not null, unique      |

-   authorId references `Users` table

## `Questions`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| order       | integer   | not null              |
| text        | string    | not null              |
| surveyId    | integer   | not null              |

-   surveyId references `Surveys` table

## `Responses`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| value       | numeric   | not null, unique      |
| userId      | integer   | not null              |
| questionId  | integer   | not null              |

-   userId references `Users` table
-   questionId references `Questions` table