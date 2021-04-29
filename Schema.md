Users

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | PK, auto-incr|
| Name | string | notNull |
| Email | string | unique, notNull, indexed |
| Bio | text | |
|HashedPassword | string.binary | notNull |
| Avatar | string | |
| createdAt | timestamp | notNull |
| updatedAt | timestamp | notNull |

Questions

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | pk, auto-incr |
| Title | string | notNull | 
| Query | text | notNull | 
| ownerId | integer | fk, notNull, ref: Users.id | 
| createdAt | timestamp | notNull |
| updatedAt | timestamp | notNull |

Answers 

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | pk, auto-incr | 
| answer | text | notNull | 
| ownerId | integer | fk, notNull, ref: Users.id | 
| questionId | integer | fk, notNull, ref: Questions.id | 
| content | text | |
| createdAt | timestamp | notNull |
| updatedAt | timestamp | notNull |

Votes

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | pk, auto-incr | 
| ownerId | integer | fk, notNull, ref: Users.id | 
| questionId | integer | fk, notNull, ref: Questions.id | 
| value | boolean | notNull|
| createdAt | timestamp | notNull |
| updatedAt | timestamp | notNull |

Visual Associations 

![](https://github.com/nathanblaz/ddiy-stack-overflow-clone/blob/4dc10c0531e0204a0a7a40764f050f72aba4cd1c/data-model.png)
