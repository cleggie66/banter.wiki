# Database Schema

<img width="709" alt="Screen Shot 2023-04-05 at 7 21 29 PM" src="https://user-images.githubusercontent.com/98922382/230256238-61bb6e9e-bb98-48c4-b5af-850ba2eb28ab.png">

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


## User Channels (users and channels join table)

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
sender_id| Integer     | Not null, foreign key (users) |
 recipient_id| Integer     | Not null, foreign key (users) |

## Group Direct Messages

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| message  | Varchar   | Not null   |
sender_id| Integer     | Not null, foreign key (users) |
 created_at| Varchar     | Not null |

## Group Direct Message Users (users and group direct message join table)

| Column Name | Data Type | Constraints |
| ---------------- | ---------------- | ---------------- |
| id   | Integer   | Primary key, not null, unique   |
| group_id   | Integer   | Not null, foreign key (group direct message)   |
  user_id| Integer     | Not null, foreign key (users) |