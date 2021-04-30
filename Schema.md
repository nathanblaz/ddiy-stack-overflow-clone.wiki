Users

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| Name | string | not null |
| Email | string | unique, not null, indexed |
| Bio | text | |
| HashedPassword | string.binary | not null |
| Avatar | string | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* index on `email, unique: true`

Questions

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| Title | string | not null | 
| Query | text | notNull | 
| ownerId | integer | not null, foreign key | 
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `ownerId` references `Users` table

Answers 

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key | 
| answer | text | not null | 
| ownerId | integer | not null, foreign key | 
| questionId | integer | not null, foreign key | 
| content | text | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `ownerId` references `Users` table
* `questionId` references `Questions` table

Votes

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key | 
| ownerId | integer | not null, foreign key | 
| questionId | integer | not null, foreign key | 
| value | boolean | not null|
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `ownerId` references `Users` table
* `questionId` references `Questions` table 

Visual Associations 

![](https://github.com/nathanblaz/ddiy-stack-overflow-clone/blob/4dc10c0531e0204a0a7a40764f050f72aba4cd1c/data-model.png)
