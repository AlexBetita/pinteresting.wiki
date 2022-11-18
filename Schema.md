Schema

[Link to diagram](https://dbdiagram.io/d/6373e6bfc9abfc611172e5e7?fbclid=IwAR1MXvLV8_cjBDG_91Rm6Vw0epnVM2uXhQ5IfI2VUdhL5AiFKCX5_XFhZIU)

![Untitled (27)](https://user-images.githubusercontent.com/77173456/202613076-0e9d8a59-3a98-4915-a683-fcb9354811fd.png)

### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | integer | primary key, auto increment|
| email | varchar | not null |
| password | varchar | not null |
| first_name | varchar(30) | nullable, defaults to email |
| last_name | varchar(30) | nullable |
| username | varchar(3:30) | nullable, defaults to email |
| pronouns | enum | nullable |
| about | text(500) | nullable |
| website | text(500) | nullable |
| age | integer(3) | not null |
| profile_visits | integer | default 0 |
| gender | varchar(30) | nullable |
| language | enum | nullable |
| country | enum | nullable |
| deactivated | boolean | default false |
| profile_pic | varchar | nullable |
| finished_signup | boolean | default false |

### pins
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| link | varchar | nullable |
| media_url | varchar | not nullable |
| title | varchar | nullable |
| description | text(500) | nullable |
| alt_text | text(500) | nullable |
| website | varchar | nullable |
| pin_clicks | integer | default 0 |
| impressions | integer | default 0 |
| saves | integer | default 0 |
| is_commentable | boolean | default true |
| notes_to_self | varchar | nullable |
| board_id | integer| not null, FK(boards.id < pins.board_id) |

### follows
|column name| data type| constraints|
|-------|-------|------|
| id    | integer | primary key, auto increment|
| follower_id | integer | not null, FK(follows.follower_id < users.id) |
| followee_id | integer | not null, FK(follows.followee_id < users.id) |
| is_following | integer | default true |
| unique_room_id | integer | not null |

### messages
|column name| data type| constraints|
|-------|-------|------|
| id    | integer | primary key, auto increment|
| message | varchar | not null |
| follows_id | integer | not null, FK(messages.follows_id < follows.id) |


### collaborators
|column name| data type| constraints|
|-------|-------|------|
| id    | integer | primary key, auto increment|
| booard_id | integer | not null, FK(collaborators.board_id < boards.id ) |
| user_id| integer | not null, FK(collaborators.user_id < users.id)  |
| is_collaborating | boolean| default true |

### replies
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| reply| varchar | not null |
| comment_id | integer | not null, FK(replies.comment_id > comments.id) |
| user_id | integer | not null, FK(replies.user_id > users.id) |

### likes
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| comment_id | integer | not null, FK(likes.comment_id > comments.id) |
| user_id | integer | not null, FK(likes.user_id > users.id) |
| helfpul | boolean | default false |
| liked | boolean | default false |

### comments
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| comment | varchar | not null |
| pin_id | integer | not null, FK(comments.pin_id > pins.id) |
| user_id | integer | not null, FK(comments.user_id > users.id) |

### saved_pins
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| saved | boolean | default true |
| pin_id | integer | not null, FK(saved_pins.pin_id < pins.id) |
| user_id | integer | not null, FK(saved_pins.user_id < users.id) |

### histories
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| user_id | integer | not null, FK(histories.user_id < users.id) |
| pin_id | integer | not null, FK(histories.pin_id < pins.id) |
| on_history | boolean| default true |

### user_topics
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| topic_id| integer | not null, FK(user_topics.topic_id < topics.id) |
| user_id | integer | not null, FK(user_topics.user_id < users.id) |
| has_topic | boolean | default true|

### boards
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| name | varchar(50) | not null |
| board_cover | varchar | not null |
| is_secret | boolean | default false |
| user_id | integer | not null, FK(boards.user_id < users.id) |
| pin_id| integer | not null, FK(boards.pin_id < pins.id) |

### topics
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| topic | varchar(30) | not null |
| img_url | varchar | not null |

### pins_topic
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| topic_id| integer | not null, FK(pins_topic.topic_id < topics.id) |
| pins_id| integer | not null, FK(pins_topic.pins_id < pins.id) |



