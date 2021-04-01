 # Users 
| column name    | data type     | details          |
|----------------|---------------|------------------|
| id             | integer       | PK NOT NULL      |
| username       | string(100)   | NOT NULL, unique |
| email          | string(100)   | NOT NULL, unique |
| hashedPassword | string.binary | NOT NULL         |


# Lists
| Lists       | data type  | details                          |
|-------------|------------|----------------------------------|
| id          | integer    | PK NOT NULL                      |
| name        | string(50) | NOT NULL, unique                 |
| dueDate     | date       |                                  |
| userId      | integer    | FK references: Users.id NOT NULL |
| completed   | boolean    | default = false                  |

# Tasks
| Tasks       | data type   | details                          |
|-------------|-------------|----------------------------------|
| id          | integer     | PK NOT NULL                      |
| description | string(200) | NOT NULL                         |
| notes       | string(500) |                                  |
| dueDate     | date        |                                  |
| completed   | boolean     | default = false                  |
| listId      | integer     | FK references: Lists.id NOT NULL |

