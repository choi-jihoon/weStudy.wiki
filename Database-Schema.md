# MVP Database Schema
![Db Schema](https://cdn.discordapp.com/attachments/834283703039033359/943632719185854494/unknown.png)

# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string        | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| image     	| string	| default=defaultImage  |

# Groups
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| owner_id      | integer       | not null, foreign key  | 
| group_name    | string        | not null  |
| description   | string        | not null  |
| group_image   | string        | default=defaultImage | 

* `owner_id` references `users` table

# Study Groups
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| user_id       | integer       | not null, foreign key  | 
| group_id      | integer       | not null, foreign key  | 

* many to many join table between users and groups
* `user_id` references `users` table
* `group_id` references `groups` table

# Rooms
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| group_id      | integer       | not null, foreign key  | 
| user_id       | integer       | not null, foreign key  | 
| room_name     | string        | not null  | 

* `group_id` references `groups` table
* `user_id` references `users` table

# Notes
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| group_id      | integer       | not null, foreign key  | 
| user_id       | integer       | not null, foreign key  | 
| note_text     | string        | not null  | 
| created_at     | datetime     | not null  | 
| updated_at    | datetime     | not null  | 

* `group_id` references `groups` table
* `user_id` references `users` table

# Chat
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| room_id      | integer       | not null, foreign key  | 
| user_id       | integer       | not null, foreign key  | 
| message       | string        | not null  | 
| created_at     | datetime     | not null  |


* `room_id` references `rooms` table
* `user_id` references `users` table



# Database Schema with Bonuses

![Db Schema with Bonuses](https://cdn.discordapp.com/attachments/834283703039033359/942926531133587496/unknown.png)