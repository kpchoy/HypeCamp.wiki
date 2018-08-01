
# Users:
| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| email      | string      |   not null, indexed, unique    |
| first_name      | string      |   not null    |
| last_name      | string      |   not null |
| password_digest | string      |    not null    |
| session_token | string      |    not null, indexed, unique    |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |

* index on email, unique: true
* index on session_token, unique: true

# Campsite:

| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| owner_id      | integer | not null, indexed, foreign key    |
| title      | string      |   not null, unique    |
| pricing      | integer      |   not null    |
| description | text      |    not null    |
| state     | string      |   not null    |
| city      | string      |   not null |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |

# Comments:

| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| body      | string      |   not null    |
| author_id      | string      |   not null, foreign key    |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |

* index on email, unique: true
* index on session_token, unique: true

# Bookings:
| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| campsite_id      | integer | not null, indexed, foreign key    |
| guest_id      | integer | not null, indexed, foreign key    |
| guests_total       | integer      |   not null |
| check in      | string      |   not null, unique |
| check out      | string      |   not null, unique |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |