# Database Schema
![image](https://github.com/Alex-Kim-SD/Totally-Who/assets/121044844/db47c82c-7194-436f-9125-08104eb17ec8)

## Table: users
| Column   | Type    |
|----------|---------|
| id       | Integer (Primary Key) |
| username | Varchar |
| password | Varchar |
| email    | Varchar |

## Table: bots
| Column   | Type    |
|----------|---------|
| id       | Integer (Primary Key) |
| name     | Varchar |
| user_id  | Integer (Foreign Key, References users.id) |
| settings | Text (JSON)    |

## Table: conversation_settings
| Column          | Type    |
|-----------------|---------|
| id              | Integer (Primary Key) |
| user_id         | Integer (Foreign Key, References users.id) |
| setting_details | Text (JSON)    |

## Table: debates
| Column                  | Type    |
|-------------------------|---------|
| id                      | Integer (Primary Key) |
| conversation_setting_id | Integer (Foreign Key, References conversation_settings.id) |
| initiator_bot_id        | Integer (Foreign Key, References bots.id) |
| opponent_bot_id         | Integer (Foreign Key, References bots.id) |
| start_time              | Timestamp |
| end_time                | Timestamp |
| topic                   | Varchar |
| result                  | Varchar |

## Table: transcripts
| Column   | Type    |
|----------|---------|
| id       | Integer (Primary Key) |
| debate_id | Integer (Foreign Key, References debates.id) |
| bot_id    | Integer (Foreign Key, References bots.id) |
| message  | Text    |
| time     | Timestamp |

## Relationships
- transcripts.debate_id > debates.id // many-to-one
- transcripts.bot_id > bots.id // many-to-one
- bots.user_id > users.id // many-to-one
- conversation_settings.user_id > users.id // many-to-one
- debates.conversation_setting_id > conversation_settings.id // many-to-one
- debates.initiator_bot_id > bots.id // many-to-one
- debates.opponent_bot_id > bots.id // many-to-one
