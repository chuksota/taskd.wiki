![Alt text](./images/database-schema.png)
![Alt text](relative/images/database-schema.jpg?raw=true "Title")

 # Users 
| column name    | data type     | details          |
|----------------|---------------|------------------|
| id             | integer       | PK NOT NULL      |
| username       | string(100)   | NOT NULL, unique |
| email          | string(100)   | NOT NULL, unique |
| hashedPassword | string.binary | NOT NULL         |

* Users have many Lists

# Lists
| Lists       | data type  | details                          |
|-------------|------------|----------------------------------|
| id          | integer    | PK NOT NULL                      |
| name        | string(50) | NOT NULL, unique                 |
| dueDate     | date       |                                  |
| userId      | integer    | FK references: Users.id NOT NULL |
| completed   | boolean    | default = false                  |

* Lists belongs to Users
* Lists have many Tasks

# Tasks
| Tasks       | data type   | details                          |
|-------------|-------------|----------------------------------|
| id          | integer     | PK NOT NULL                      |
| description | string(200) | NOT NULL                         |
| notes       | string(500) |                                  |
| dueDate     | date        |                                  |
| completed   | boolean     | default = false                  |
| listId      | integer     | FK references: Lists.id NOT NULL |

* Tasks belongs to Lists