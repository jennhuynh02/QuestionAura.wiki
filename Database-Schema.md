This is our schema:

# **`users`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `username`        | string        | not null,indexed,unique |
| `password_digest` | string        | not null                |
| `session_token`   | string        | not null,indexed,unique |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many questions
* has_many answers

# **`questions`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `title`           | string        | not null                |
| `body`            | text          | not null                |
| `author_id`       | integer       | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* `author_id` references users
* belongs_to user
* has_many answers
* belongs_to topic

# **`answers`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `question_id`     | integer       | not null,indexed,foreign key |
| `body`            | text          | not null                |
| `responder_id`    | string        | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* `responder_id` references `users`
* `question_id` references `questions`
* belongs_to question
* belongs_to user


# **`topics`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `topic_id`        | integer       | not null, primary key   |
| `question_id`     | integer       | not null, primary key   |
| `tag`             | string        | not null, unique        |
* self joins table
* has_many questions


BONUS SCHEMAS:
# **`response_shares`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `response_id`     | integer       | not null,indexed,foreign key |
| `viewer_id`       | integer       | not null,indexed,foreign key |
| `responder_id`    | string        | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* `responder_id` references `users`
* `question_id` references `questions`
* index on `[:responder_id, :title_id], index: true`


# **`upvotes`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `viewer_id`       | integer       | not null,indexed,foreign key |
| `response_id`     | integer       | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `[:response_id, :viewer_id], index: true`


# **`downvotes`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `viewer_id`       | integer       | not null,indexed,foreign key |
| `downvoteable_type` | string      | not null                |
| `downvoteable_id`   | integer     | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `[:downvoteable_type, :downvoteable_id], index: true`
* polymorphic table to downvote both: questions and responses


# **`follows`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `user_id`         | integer       | not null,indexed,foreign key |
| `followable_type` | string        | not null
| `followable_id`   | integer       | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `[:followable_type, :followable_id], index: true`
* polymorphic table to follow both: questions and other users

