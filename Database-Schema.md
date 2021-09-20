# **Database Schema**
>[Rendered Image View of Schema](https://dbdiagram.io/embed/6143d5a8825b5b0146062987)
## `Users`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| username       | string      | not null, indexed, unique
| biography      | string      | default: "Equilibrium Author"
| img_url        | string      | 
| hashedPassword | string      | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

* index on `email, unique: true`

## `Topics`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| name           | string      | not null


## `Posts`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| userId         | integer     | not null, foreign key
| topicId        | integer     | foreign key
| title          | string      | not null
| content        | string      | not null
| img_url        | string      | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

* `userId` references `Users` table
* `topicId` references `Topics` table

## `Comments`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| userId         | integer     | not null, foreign key
| post Id        | integer     | not null, foreign key
| comment        | string      | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

* `userId` references `Users` table
* `postId` references `Posts` table

## `UserFollows`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| userId         | integer     | not null, foreign key
| followId       | integer     | not null, foreign key

* `userId` references `Users` table
* `followId` references `Users` table

## `TopicFollows`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| userId         | integer     | not null, foreign key
| topicId        | integer     | not null, foreign key

* `userId` references `Users` table
* `topicId` references `Topics` table

## `Votes`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| userId         | integer     | not null, foreign key
| postId         | integer     | not null, foreign key
| vote_count     | integer     | not null, default: 0

* `userId` references `Users` table
* `postId` references `Posts` table