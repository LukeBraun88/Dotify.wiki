
## [](#Users)`Users`

| column name      | data type  | details                   |
| ---------------- | ---------  | ------------------------- |
| `id`             | integer    | not null, primary key     |
| `username`       | string(30) | not null, indexed, unique |
| `email`          | string(256)| not null, indexed, unique |
| `hashedPassword` | string     | not null                  |
| `profileImageUrl`| string     |                           |
| `createdAt`      | datetime   | not null                  |
| `updatedAt`      | datetime   | not null                  |

- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Songs` association

## [](#Songs)`Songs`

| column name  | data type | details                        |
| ------------ | --------- | ------------------------------ |
| `id`         | integer   | not null, primary key          |
| `name`       | string(25)| not null                       |
| `artist`     | string(25)| not null                       |
| `filePath`   | string    | not null                       |
| `key`        | string    | not null                       |
| `userId`     | integer   | not null, indexed, foreign key |
| `createdAt`  | datetime  | not null                       |
| `updatedAt`  | datetime  | not null                       |

- `userId` references `Users` table
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Users` association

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
