



![Code Hunt Database Schema](https://ibb.co/48gJ94D)



Schema for PostgreSQL using Sequelize ORM

## `Users`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|varchar(36)|not null, indexed, primary key|
|`first_name`|varchar(20)|not null|
|`last_name`|varchar(20)|not null|
|`email`|varchar(20)|not null, unique|
|`hashedPassword`|binary|not null|
|`bio`|text|not null|
|`username`|varchar(20)|not null, unique|
|createdAt|datetime|not null|
|updatedAt|datetime|not null|

* Sequelize `hasMany` `comments` association
* Sequelize `hasMany` `videos` association

## `Comments`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`userId`|integer|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `belongsTo` `users` association
* Sequelize `belongsTo` `videos` association

## `Videos`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|varchar(30)|not null|
|`description`|text|not null|
|`link`|varchar(50)|unique, not null|
|`languageId`|integer|unique, not null|
|`userId`|integer|unique, not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `hasMany` `comments` association
* Sequelize `belongsTo` `users` association 
* Sequelize `belongsTo` `languages`association

## `Languages`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`name`|varchar(20)|not null|

* Sequelize `hasMany` `videos` association 