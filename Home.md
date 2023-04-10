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
  description| Varchar     | Varchar |
| workspace_id | Integer | Not null, foreign key (workspaces)
| is_channel | Boolean | Not null


## Channel Members (users and channels join table)

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| user_id   | Integer   | Not null, foreign key (users)   |
  channel_id| Integer     | Not null, foreign key (channels) |


## Direct Messages

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| message  | Varchar   | Not null   |
| sender_id| Integer     | Not null, foreign key (users) |
| recipient_id| Integer     | Not null, foreign key (users) |
| created_at | Varchar | Not null



## Group Messages (for both channels and group DMs)

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| message  | Varchar   | Not null   |
| sender_id| Integer     | Not null, foreign key (users) |
| group_id | Integer | Foreign key (groups) |
| channel_id | Integer | Foreign key (channels)
| created_at| Varchar     | Not null |

## Group Members (Join table for members and groups)

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| group_id   | Integer   | Not null, foreign key (groups)   |
| user_id| Integer     | Not null, foreign key (users) |

## Groups

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |

## Workspaces

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| name   | Varchar   | Not null  |
| member_count | Integer     | Not null |
| icon | Varchar | |

## Workspace Users (Join table between workspaces and users)

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| user_id   | Integer   | Not null, foreign key (users)   |
| workspace_id | Integer     | Not null, foreign key (workspaces) |