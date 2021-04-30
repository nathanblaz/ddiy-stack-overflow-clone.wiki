Users

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| Name | string | notNull |
| Email | string | unique, notNull, indexed |
| Bio | text | |
| HashedPassword | string.binary | notNull |
| Avatar | string | |
| createdAt | timestamp | notNull |
| updatedAt | timestamp | notNull |

* index on `email, unique: true`

Questions

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| Title | string | notNull | 
| Query | text | notNull | 
| ownerId | integer | notNull, foreign key | 
| createdAt | timestamp | notNull |
| updatedAt | timestamp | notNull |

* `ownerId` references `Users` table

Answers 

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key | 
| answer | text | notNull | 
| ownerId | integer | notNull, foreign key | 
| questionId | integer | notNull, foreign key | 
| content | text | |
| createdAt | timestamp | notNull |
| updatedAt | timestamp | notNull |

* `ownerId` references `Users` table
* `questionId` references `Questions` table

Votes

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key | 
| ownerId | integer | notNull, foreign key | 
| questionId | integer | notNull, foreign key | 
| value | boolean | notNull|
| createdAt | timestamp | notNull |
| updatedAt | timestamp | notNull |

* `ownerId` references `Users` table
* `questionId` references `Questions` table 

Visual Associations 

![](https://github.com/nathanblaz/ddiy-stack-overflow-clone/blob/4dc10c0531e0204a0a7a40764f050f72aba4cd1c/data-model.png)
