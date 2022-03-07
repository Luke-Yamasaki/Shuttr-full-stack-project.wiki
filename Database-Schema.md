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