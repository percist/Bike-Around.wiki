Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `email`           | varchar(200)| not null, unique          |
| `hashedPassword`  | varchar(20) | not null                  |
| `streetAddress1`  | string(256) | not null     |
| `streetAddress2`  | string(256) | not null     |
| `city`  | string(256) | not null     |
| `state`  | string(2) | not null     |
| `zip`  | integer(5) | not null     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `hasMany` `UserInterestSizes` association
- Sequelize `hasMany` `UserInterestTypes` association
- Sequelize `hasMany` `UserProfilePictures` association
- Sequelize `hasMany` `Bookings` association
- Sequelize `hasMany` `BikeRatings` association

## `Bookings`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `listingId`       | integer     | not null, foreign key     |
| `userId`          | integer     | not null, foreign key     |
| `startDay`        | datetime    | not null                  |
| `endDay`          | datetime    | not null                  |
| `status`          | string(50)  | not null                  |
| `duration`        | integer     | not null                  |
| `zip`             | integer(5)  | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `listingId` references `Listings` table
- `userId` references `Users` table
- Sequelize `hasOne` `Listings` association
- Sequelize `hasOne` `Users` association

