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

# Campsite:

| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| owner_id      | integer | not null, indexed, foreign key    |
| title      | string      |   not null, unique    |
| description | text      |    not null    |
| daily_rate      | integer      |   not null    |
| state     | string      |   not null    |
| city      | string      |   not null |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |

# Bookings:
| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| campsite_id      | integer | not null, indexed, foreign key    |
| guest_id      | integer | not null, indexed, foreign key    |
| guests_total       | integer      |   not null |
| check_in      | string      |   not null, unique |
| check_out      | string      |   not null, unique |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |

# Reviews:

| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| body      | string      |   not null    |
| author_id      | integer      |   not null, foreign key    |
| camp_site_id      | integer      |   not null, foreign key    |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |

# Campsite Photos:
| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| campsite_id      | integer | not null, indexed, foreign key    |
| image_url      | string | not null   |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |

# Activities:
| Column Name        | Data Type     | Details  |
| ------------- |-------------| -----   |
| id      | integer | not null, primary key    |
| campsite_id      | integer | not null   |
| biking      | string | not null    |
| boating      | string | not null    |
| fishing      | string | not null  |
| hiking       | string      |   not null |
| paddling      | string      |   not null |
| climbing      | string      |   not null |
| swimming      | string      |   not null |
| wildlife_watching      | string      |   not null |
| created-at | date      |    not null    |
| updated-at | date      |    not null    |