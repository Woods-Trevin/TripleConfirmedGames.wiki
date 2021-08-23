# Database Schema
## `users`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   username    | String      | not null, unique  |
|   firstName    | String      | not null  |
| lastName | String      | not null    |
| email | String      | not null, unique    |
| hashedPassword | String      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* Email `unique: true`
* hashedPassword `unique: true`
 
## `games`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|    title   | String      | not null, unique  |
| studio | String      | not null    |
| avgCleanRating | int      | not null    |
| description |  String     | not null    |
| releaseDate | varchar      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
 
 
## `shelves`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   name    |String|  not null |
|  user_id |    Integer   |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `user_id` references `users` table
 
## `slapOns`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
| game_id |   Integer    |  foreign key   |
| shelf_id |   Integer    |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `game_id` references `games` table
* `shelf_id` references `shelves` table
 
## `gameCleanRatings`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   rating    |   Integer    |  not null |
| user_id |  Integer |  not null, foreign key   |
| game_id |   Integer    |   not null, foreign key  |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `user_id` references `users` table
* `game_id` references `games` table
 
## `reviewlikes`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   like | boolean | not null  |
| reviews_Id | Integer |  not null, foreign key   |
| user_id | Integer |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `user_id` references `users` table
* `reviews_Id` references `reviews` table
 
## `reviews`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
| title      | varchar | not null |
|  content  |    varchar  |  not null |
| user_id |    Integer   |   not null, foreign key  |
| game_id |    Integer   |   not null, foreign key  |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `user_id` references `users` table
* `game_id` references `games` table