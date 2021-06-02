## Users

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| username         | varchar   | not null             |
| email            | varchar   | not null, unique     |
| hashed_password  | varchar   | not null             |

## Comments

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| userId           | int       | not null, fk         |
| forumId          | int       | not null, fk         |
| comment          | varchar   | not null             |

## Instruments

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| symbol           | varchar   | not null             |
| name             | varchar   | not null             |

## Tradeplans

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| instrumentId     | int       | not null, fk         |
| title            | varchar   | not null             |
| description      | text      | not null             |
| image            | varchar   | not null             |
| public           | boolean   | not null             |


## Subscriptions

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| subscriberId     | int       | not null, fk         |
| providerId       | int       | not null, fk         |

