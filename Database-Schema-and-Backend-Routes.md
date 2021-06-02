# Database Schema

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

# Backend Routes
### `/`
* GET - Displays home page
### `/signup`
* GET - Displays signup form
* POST - Submits signup form
### `/login`
* GET - Displays login form
* POST - Submits login form
### `/<instrumentId>`
* GET - Displays an instrument's detail page, including comment section and tradeplans
* POST - Adds a comment to an for a specific instrument
### `/tradeplan`
* GET - Displays trade planning page
* POST - Creates a new trade plan for a user
### `/tradeplan/<id>`
* GET - Displays a trade plan details page
* PUT - Edits a trade plan for user
* DELETE - Deletes a trade plan for user
### `/<userId>`
* GET - Displays a user's profile page including their trade plans and subscriptions



