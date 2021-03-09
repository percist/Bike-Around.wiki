Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `email`           | varchar(200)| not null, unique          |
| `phoneNumber`     | varchar(12)| not null,          |
| `hashedPassword`  | varchar(20) | not null                  |
| `firstName`       | varchar(50) | not null                  |
| `lastName`        | varchar(50) | not null                  |
| `zip`             | integer(5)  | not null     |
| `phoneNumber`             | string(30)  |      |
| `profilePictureUrl`             | string(256)  |      |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

## `Bookings`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `listingId`       | integer     | not null, foreign key     |
| `userId`          | integer     | not null, foreign key     |
| `startDay`        | datetime    | not null                  |
| `endDay`          | datetime    | not null                  |
| `status`          | varchar(50)  | not null                  |
| `duration`        | integer     | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `listingId` references `Listings` table
- `userId` references `Users` table
- Sequelize `belongsTo` `Listings` association
- Sequelize `belongsTo` `Users` association

## `Listings`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `typeId`          | integer     | not null, foreign key     |
| `sizeId`          | integer     | not null, foreign key     |
| `ownerId`         | integer     | not null, foreign key     |
| `brand`           | varchar(50)  | not null                  |
| `model`           | varchar(50)  | not null                  |
| `pricePerDay`     | integer     | not null                  |
| `isAvailable`     | boolean     | not null                  |
| `title`          | varchar(256)     | not null    |
| `description`          | text     | not null     |
| `nearestCity`          | varchar(100)     | not null     |
| `latitude`          | float     | not null    |
| `longitude`          | float     | not null     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `typeId` references `BikeTypes` table
- `sizeId` references `BikeSizes` table
- `ownerId` references `Users` table
- Sequelize `hasOne` `Users` association
- Sequelize `belongsTo` `BikeTypes` association
- Sequelize `belongsTo` `BikeSizes` association
- Sequelize `belongsToMany` `Pictures` association through ListingBikePictures

## `Pictures`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `url`              | string(256)     | not null, primary key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `belongsToMany` `Listings` through 'ListingBikePictures'

## `Listing Bike Pictures`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `bikePictureId`   | integer     | not null, foreign key     |
| `lisingId`        | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `bikePictureId` references `Pictures` table
- `listingId` references `Listings` table

## `Bike Types`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `type`            | varchar(20) | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `hasMany` `Listings` association

## `Bike Sizes`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | varchar(20) | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `hasMany` `Listings` association

![image](https://github.com/percist/Bike-Around/blob/master/Bike-Around-DB-Schema.png)