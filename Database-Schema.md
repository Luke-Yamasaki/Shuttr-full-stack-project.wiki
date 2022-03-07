# Database diagram
![Shuttr DB Diagram](https://drive.google.com/file/d/1zM4pUfQeZlX76MXurCgPpLGJC1XQ-SuQ/view?usp=sharing)

# Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| firstName       | varchar   | not null              |
| lastName        | varchar   | not null              |
| email           | varchar   | not null, unique      |
| age             | int       | not null              |
| hashedPassword  | varchar   | not null              |
| created_at      | timestamp | not null              |
| updated_at      | timestamp | not null              |

# Images

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | varchar   | not null              |
| title       | varchar   | not null              |
| description | text      |                       |
| imageUrl    | varchar   | not null              |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |

# Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | varchar   | not null              |
| imageId     | varchar   | not null              |
| content     | text      |                       |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |

# Tags
Tags do not have a userId reference, but will have a created at key value pair. (This will be implemented to prevent users from registering hundreds or thousands of tags and finding ways to sell tag ownership to other members.)

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | varchar   | not null              |
| created_at  | timestamp | not null              |

# ImageTag

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| imageId     | int       | not null              |
| userId      | int       | not null              |



