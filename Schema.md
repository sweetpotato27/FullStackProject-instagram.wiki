### **`users`**

| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, unique, indexed      |
| `email`           | string    | not null, unique, indexed      |
| `session_token`   | string    | not null, unique, indexed      |
| `password_digest` | string    | not null                       |
| `website`         | string    | unique                         |
| `bio`             | string    | limit: 200                     |
| `display_name`    | string    | limit: 50                      |
| `phone_number`    | string    | limit: 15                      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

### **`posts`**

| Column Name        | Data Type | Details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key, indexed |
| `user_id`          | integer   | not null, unique, indexed      |
| `image_url`        | integer   | not null                       |
| `liker_id`         | integer   | not null, unique, indexed      |
| `caption`          | string    | not null                       |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

### **`post likes`**

| Column Name        | Data Type | Details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key, indexed |
| `liker_id`         | integer   | not null, unique, indexed      |
| `post_id`          | integer   | not null, unique, indexed      |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
| `liker_id, post_id`|           | unique, indexed                |

### **`comments`**

| Column Name        | Data Type | Details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key, indexed |
| `user_id`          | integer   | not null, unique, indexed      |
| `post_id`          | integer   | not null, unique, indexed      |
| `body` .           | string    | not null                       |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

## **`comment likes`**

| Column Name           | Data Type | Details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | integer   | not null, primary key, indexed |
| `liker_id`            | integer   | not null, unique, indexed      |
| `comment_id`          | integer   | not null, unique, indexed      |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |
| `liker_id, comment_id`|           | unique, indexed                |

## `Associations`

### **`users`**

| Associations               | Primary Key | Foreign Key | Class Name     |
|----------------------------|-------------|-------------|----------------|
| `has_many: :posts`         | `:id`       | `user_id:`  | `:Post`        |
| `has_many: :post_likes`    | `:id`       | `user_id:`  | `:PostLike`    |
| `has_many: :comments`      | `:id`       | `user_id:`  | `:Comment`     |
| `has_many: :comment_likes` | `:id`       | `user_id:`  | `:CommentLike` |

### **`posts`**

| Associations               | Primary Key | Foreign Key | Class Name     |
|----------------------------|-------------|-------------|----------------|
| `belongs_to: :user`        | `:id`       | `user_id:`  | `:Post`        |
| `has_many: :likes`         | `:id`       | `post_id:`  | `:PostLike`    |
| `has_many: :comments`      | `:id`       | `post_id:`  | `:Comment`     |

### **`post likes`**

| Associations               | Primary Key | Foreign Key  | Class Name    |
|----------------------------|-------------|--------------|---------------|
| `belongs_to: :user`        | `:id`       | `user_id:`   | `:User`       |
| `belongs_to: :post`        | `:id`       | `post_id:`   | `:Post`       |
 

### **`comments`**

| Associations               | Primary Key | Foreign Key | Class Name     |
|----------------------------|-------------|-------------|----------------|
| `belongs_to: :user`        | `:id`       | `user_id:`  | `:User`        |
| `belongs_to: :post`        | `:id`       | `image_id:` | `:Post`        |
| `has_many: :likes`         | `:id`       | `user_id:`  | `:Comment`     |

### **`comment likes`**

| Associations               | Primary Key | Foreign Key  | Class Name    |
|----------------------------|-------------|--------------|---------------|
| `belongs_to: :user`        | `:id`       | `user_id:`   | `:User`       |
| `belongs_to: :comment`     | `:id`       | `comment_id:`| `:Comment`    |


#### [Home](https://github.com/BabyDylPo/FullStackProject-instagram/wiki)
#### [Sample State](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Sample-State)
#### [MVP List](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/MVP-List)
#### [Front End Routes](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Front-End-Routes)
#### [Back End Routes](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Back-End-Routes)