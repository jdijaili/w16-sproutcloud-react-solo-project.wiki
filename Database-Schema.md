[Database Diagram](https://dbdiagram.io/d/61d693113205b45b73d91c1f)

## `users`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar | not null |
| email | varchar | not null, unique |
| hashedPassword | STRING.BINARY | not null |

## `songs`
| column name | data type | constraints|
|-------------|-----------|------------|
| id | integer | not null, primary key |
| title | varchar(100) | not null |
| description | varchar(500) | not null |
| songUrl | varchar | not null |
| imgUrl | varchar | not null |
| userId | int | not null |
* `userId` references `users` table

## `genres`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| name | varchar | not null |

## `playlists`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| title | varchar | not null |
| userId | integer | not null |
* `userId` references `users` table

## `playlistsSongsJoin`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| playlistId | integer | not null |
| songId | integer | not null |
* `playlistId` references `playlists` table
* `songId` references `songs` table

## `genresSongsJoin`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| genreId | integer | not null |
| songId | integer | not null |
* `genreId` references `genres` table
* `songId` references `songs` table
