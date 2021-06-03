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
| instrument_id    | int       | not null, fk         |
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
| creator_id       | int       | not null, fk         |
| instrument_id    | int       | not null, fk         |
| title            | varchar   | not null             |
| description      | text      | not null             |
| image            | varchar   | not null             |
| public           | boolean   | not null             |


## Subscriptions

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| follower_id      | int       | not null, fk         |
| followed_id      | int       | not null, fk         |

## Starred

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| follower_id      | int       | not null, fk         |
| tradeplan_id     | int       | not null, fk         |


# Backend Routes
### `api/`
* GET - Returns data for home page if data is necessary
### `api/signup`
* POST - Submits signup form
### `api/login`
* POST - Submits login form
### `api/instruments/<instrumentId>`
* GET - Returns comments and tradeplans for specified instrument
* POST - Adds a comment to an for a specific instrument
### `api/tradeplan`
* GET - Returns data for trade planning page if data is necessary
* POST - Creates a new trade plan for a user
### `api/tradeplan/<tradeplanId>`
* GET - Returns a trade plan's data
* PUT - Edits a trade plan for user
* DELETE - Deletes a trade plan for user
### `api/users/<userId>`
* GET - Returns a user's trade plans, subscriptions, and starred trade plans
### `api/tradeplan/<tradeplanId>/star`
* POST - Add a single tradeplan to followed list
* DELETE - Remove a single tradeplan from followed list
### `api/subscribe/<userId>`
* POST - Subscribe to a users tradeplans
* DELETE - Unsubscribe from a users tradeplans

