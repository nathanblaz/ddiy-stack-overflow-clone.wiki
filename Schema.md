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

![](https://github.com/nathanblaz/ddiy-stack-overflow-clone/blob/1c94af676d635a406ec7d3cc3fe41da5eda87e0a/Screen%20Shot%202021-04-28%20at%204.08.09%20PM.png)
