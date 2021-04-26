# Database Schema
<img src="https://i.ibb.co/BCzwBzs/Screen-Shot-2021-04-26-at-2-21-36-PM.png">

## `Tags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `Categories`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `Users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| admin           | boolean   | not null              |
| username        | string    | not null              |
| email           | string    | not null              |
| profile_img     | string    |                       |
| funds           | float     | not null              |
| hashed_password | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## `Listings`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| listing_img | string    | not null              |
| price       | float     | not null              |
| category_id | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `ListingTags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| tags_id     | integer   | not null              |
| listings_id | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `Reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| score       | integer   | not null              |
| users_id    | integer   | not null              |
| listing_id  | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `Favorites`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| users_id    | integer   | not null              |
| listings_id | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |