# Database Schema


<img width="625" alt="Screen Shot 2023-04-07 at 2 08 01 PM" src="https://user-images.githubusercontent.com/98922382/230679180-f4ec9ffb-2370-46cf-a766-7d1dbd8f0f2f.png">


## Users

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| username   | Integer   | Not null, unique   |
| password   | Varchar   | Not null  |
| email      | Varchar | Not null
| first_name | Varchar | Not null
| last_name  | Varchar | Not null
| profile_picture | Varchar |
| status | Varchar |
| title | Varchar
| about_me | Varchar
| time | Varchar


## Channels

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| channel_name   | Varchar   | Not null   |
  description| Varchar     | Varchar |
| owner_id | Integer | Not null, foreign key (users)
| workspace_id | Integer | Not null, foreign key (workspaces)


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