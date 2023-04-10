# Database Schema


![db](https://user-images.githubusercontent.com/117665526/230937986-a27eefe1-f4a9-4488-a542-22c55fedb8b4.png)



## Users

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| username   | Integer   | Not null, unique   |
| hasedPassword   | Varchar   | Not null  |
| email      | Varchar | Not null
| first_name | Varchar | Not null
| last_name  | Varchar | Not null
| profile_picture | Varchar |
| title | Varchar
| about_me | Varchar


## Channels

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| name   | Varchar   | Not null   |
| workspace_id | Integer | Not null, foreign key (workspaces)
| is_channel | Boolean | Not null


## Channel Members (users and channels join table)

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| user_id   | Integer   | Not null, foreign key (users)   |
  channel_id| Integer     | Not null, foreign key (channels) |


## Messages

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| content  | Text   | Not null   |
| user_id| Integer     | Not null, foreign key (users) |
| channel_id | Integer     | Not null, foreign key (channels) |


## Workspaces

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| owner_id | Integer     | Not null, foreign key (users) |
| name   | Varchar   | Not null  |
| icon | Varchar | |

## Workspace Members (Join table between workspaces and users)

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| user_id   | Integer   | Not null, foreign key (users)   |
| workspace_id | Integer     | Not null, foreign key (workspaces) |