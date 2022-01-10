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
| description | text | not null |
| songUrl | varchar | not null |
| imgUrl | varchar | not null |
| userId | int | not null |
* `userId` references `users` table

## `playlists`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| title | varchar(100) | not null |
| userId | integer | not null |
* `userId` references `users` table

## `genres`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| name | varchar | not null |

## `playlistSongJoin`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| playlistId | integer | not null |
| songId | integer | not null |
* `playlistId` references `playlists` table
* `songId` references `songs` table

## `genreSongJoin`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| genreId | integer | not null |
| songId | integer | not null |
* `genreId` references `genres` table
* `songId` references `songs` table
