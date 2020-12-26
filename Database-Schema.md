Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `email`           | varchar(200)| not null, unique          |
| `hashedPassword`  | varchar(20) | not null                  |
| `firstName`       | varchar(50) | not null                  |
| `lastName`        | varchar(50) | not null                  |
| `streetAddress1`  | varchar(256) | not null     |
| `streetAddress2`  | varchar(256) | not null     |
| `city`            | varchar(256) | not null     |
| `state`           | varchar(2)   | not null     |
| `zip`             | integer(5)  | not null     |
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
| `status`          | varchar(50)  | not null                  |
| `duration`        | integer     | not null                  |
| `zip`             | integer(5)  | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `listingId` references `Listings` table
- `userId` references `Users` table
- Sequelize `hasOne` `Listings` association
- Sequelize `hasOne` `Users` association

## `Listings`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `typeId`          | integer     | not null, foreign key     |
| `sizeId`          | integer     | not null, foreign key     |
| `brand`           | varchar(50)  | not null                  |
| `model`           | varchar(50)  | not null                  |
| `pricePerDay`     | integer     | not null                  |
| `pricePerWeek`    | integer     | not null                  |
| `isAvailable`     | boolean     | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `typeId` references `BikeTypes` table
- `sizeId` references `BikeSizes` table
- Sequelize `hasMany` `BikeTypes` association
- Sequelize `hasMany` `BikeSizes` association

## `User Profile Pictures`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `profilePictureId`| integer     | not null, foreign key     |
| `userId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `profilePictureId` references `ProfilePictures` table
- `userId` references `Users` table
- Sequelize `hasMany` `ProfilePictures` association
- Sequelize `hasMany` `Users` association

## `Profile Pictures`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `belongsToOne` `Users` through 'UserProfilePictures'

## `Listing Bike Pictures`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `bikePictureId`   | integer     | not null, foreign key     |
| `lisingId`        | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `bikePictureId` references `BikePictures` table
- `listingId` references `Listings` table
- Sequelize `hasMany` `BikePictures` association
- Sequelize `hasMany` `Listings` association

## `Bike Pictures`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `belongsToOne` `Listings` through 'ListingBikePictures'

## `User Iterest Types`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `userId`          | integer     | not null, foreign key     |
| `typeId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `userId` references `Users` table
- `typeId` references `BikeTypes` table
- Sequelize `belongsToMany` `Users` association
- Sequelize `hasMany` `BikeTypes` association

## `Bike Types`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | varchar(20) | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `belongsToMany` `Users` through 'UserInterestTypes'
- Sequelize `belongsToMany` `Listings` association

## `User Interest Sizes`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `userId`          | integer     | not null, foreign key     |
| `sizeId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `userId` references `Users` table
- `sizeId` references `BikeSizes` table
- Sequelize `belongsToMany` `Users` association
- Sequelize `hasMany` `BikeSizes` association

## `Bike Sizes`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `size`            | varchar(20) | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `belongsToMany` `Users` through 'UserInterestSizes'
- Sequelize `belongsToMany` `Listings` association

## `Bike Ratings`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `userId`          | integer     | not null, foreign key     |
| `bookingId`       | integer     | not null, foreign key     |
| `review`          | text        | not null                  |
| `stars`           | integer     | not null                  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `userId` references `Users` table
- `sizeId` references `Bookings` table
- Sequelize `hasMany` `Users` association
- Sequelize `belongsToMany` `Bookings` association
