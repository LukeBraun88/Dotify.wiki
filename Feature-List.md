# Database Schema

## [](#Users)`Users`

| column name      | data type | details                   |
| ---------------- | --------- | ------------------------- |
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `hashedPassword` | string    | not null                  |
| `createdAt`      | datetime  | not null                  |
| `updatedAt`      | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Playlists` association

## [](#Songs)`Songs`

| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `artist`     | string    | not null              |
| `playlistId` | integer   | indexed, foreign key  |
| `createdAt`  | datetime  | not null              |
| `updatedAt`  | datetime  | not null              |

- Sequelize `belongsTo` `Playlists` association
- `playlistId` references `Playlists` table

## [](#Playlists)`Playlists`

| column name | data type | details                        |
| ----------- | --------- | ------------------------------ |
| `id`        | integer   | not null, primary key          |
| `name`      | string    | not null                       |
| `authorId`  | integer   | not null, indexed, foreign key |
| `createdAt` | datetime  | not null                       |
| `updatedAt` | datetime  | not null                       |

- `authorId` references `Users` table
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Songs` association


