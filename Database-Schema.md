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
- Sequelize `hasMany` `Likes` association

## [](#Songs)`Songs`

| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `artist`     | string    | not null              |
| `filePath`   | string    | not null              |
| `createdAt`  | datetime  | not null              |
| `updatedAt`  | datetime  | not null              |

- Sequelize `hasMany` `Likes` association

## [](#Likes)`Likes`

| column name | data type | details                        |
| ----------- | --------- | ------------------------------ |
| `id`        | integer   | not null, primary key          |
| `userId`    | integer   | not null, indexed, foreign key |
| `songId`    | integer   | not null, indexed, foreign key |
| `createdAt` | datetime  | not null                       |
| `updatedAt` | datetime  | not null                       |

- `userId` references `Users` table
- `songId` references `Songs` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Songs` association
