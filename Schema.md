This is our schema:

# **`users`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `username`        | string        | not null,indexed,unique |
| `email`           | string        | not null,indexed,unique |
| `password_digest` | string        | not null                |
| `session_token`   | string        | not null,indexed,unique |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


# **`questions`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `title`           | string        | not null                |
| `body`            | text          | not null                |
| `author_id`       | integer       | not null,indexed,foreign key |
| `followed`        | boolean       | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* `author_id` references users
* index on `[:author_id, :title_id], index: true`


# **`responses`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `question_id`     | integer       | not null,indexed,foreign key |
| `title`           | string        | not null                |
| `body`            | text          | not null                |
| `responder_id`    | string        | not null,indexed,foreign key |
| `followed`        | boolean       | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* `responder_id` references `users`
* `question_id` references `questions`
* index on `[:question_id, :title_id], index: true`
* index on `[:responder_id, :title_id], index: true`


# **`response_shares`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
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
| `viewer_id`       | integer       | not null,indexed,foreign key |
| `response_id`     | integer       | not null,indexed,foreign key |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `[:response_id, :viewer_id], index: true`


# **`downvotes`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `user_id`         | integer       | not null,indexed,foreign key |
| `downvoteable_type` | string      | not null                |
| `downvoteable_id`   | integer     | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `[:downvoteable_type, :downvoteable_id], index: true`

This is our schema:

# **`users`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `username`        | string        | not null,indexed,unique |
| `email`           | string        | not null,indexed,unique |
| `password_digest` | string        | not null                |
| `session_token`   | string        | not null,indexed,unique |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


# **`questions`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `title`           | string        | not null                |
| `body`            | text          | not null                |
| `author_id`       | integer       | not null,indexed,foreign key |
| `followed`        | boolean       | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* `author_id` references users
* index on `[:author_id, :title_id], index: true`


# **`responses`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `id`              | integer       | not null, primary key   |
| `question_id`     | integer       | not null,indexed,foreign key |
| `title`           | string        | not null                |
| `body`            | text          | not null                |
| `responder_id`    | string        | not null,indexed,foreign key |
| `followed`        | boolean       | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* `responder_id` references `users`
* `question_id` references `questions`
* index on `[:responder_id, :title_id], index: true`


# **`response_shares`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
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
| `post_id`         | string        | not null,indexed,foreign key |
| `user_id`         | integer       | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `[:post_id, :user_id], index: true`
* upvotes only for question responses


# **`downvotes`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `downvoteable_type` | string      | not null,indexed,foreign key |
| `downvoteable_id`   | integer     | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `[:upvoteable_type, :upvoteable_id], index: true`
* to downvote: questions and responses

# **`follows`**
| Column Name       | Data Type     | Details                 |
| ----------------- |:-------------:| -----------------------:|
| `followable_type` | string        | not null,indexed,foreign key |
| `followable_id`   | integer       | not null                |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |
* index on `[:followable_type, :followable_id], index: true`
* to follow: questions and other users

