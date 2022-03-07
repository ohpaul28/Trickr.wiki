## `Users`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| username      | string(20)| not null, unique          |
| email         | string(50)| not null, unique          |
| hashedPassword| string(50)| not null                  |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |

## `Photos`
| column name   | data type  | details                   |
|---------------|------------|---------------------------|
| id            | integer    | not null, primary key     |
| userId        | integer    | not null                  |
| imageURL      | string     | not null                  |
| title         | string(30) | not null                  |
| description   | string(255)|                           |
| created_at    | datetime   | not null                  |
| updated_at    | datetime   | not null                  |

## `Comments`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| userId        | integer   | not null                  |
| imageId       | integer   | not null                  |
| comment       | string    | not null                  |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |

![trickr db](https://user-images.githubusercontent.com/90789014/156856598-2ef9912a-224c-4980-8500-ab1729d83077.PNG)
