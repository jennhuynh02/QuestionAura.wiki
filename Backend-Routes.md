# HTML Endpoints

### `html`
- [ ] `GET` `/` - root (static_pages#root)

# API Endpoints

### `users`
- [ ] `POST` `/api/users` - sign up (api/users#create)

### `session`
- [ ] `POST` `/api/session` - login (api/sessions#create)
- [ ] `DELETE` `/api/session` - logout (api/sessions#destroy)

### `questions`
- [ ] `GET` `/api/questions` - show all questions (api/questions#index)
- [ ] `POST` `/api/questions` - ask a new question (api/questions#create)
- [ ] `GET` `/api/questions/question_id` - show a posted question (api/questions#show)
- [ ] `PATCH` `/api/questions/question_id` - edit question (api/questions#update)
- [ ] `DELETE` `/api/questions/question_id` - delete question (api/questions#destroy)

### `answers`
- [ ] `GET` `/api/answers` - show all answers (api/answers#index)
- [ ] `POST` `/api/answers` - new answer to question (api/answers#create)
- [ ] `GET` `/api/answers/answer_id` - show a posted answer (api/answers#show)
- [ ] `PATCH` `/api/answers/answer_id` - edit answer (api/answers#update)
- [ ] `DELETE` `/api/answers/answer_id` - delete answer (api/answers#destroy)

### `comments`
- [ ] `GET` `/api/comments` - show all comments (api/comments#index)
- [ ] `POST` `/api/comments` - new comment to answer (api/comments#create)
- [ ] `GET` `/api/comments/comment_id` - show a posted comment (api/comments#show)
- [ ] `PATCH` `/api/comments/comment_id` - edit comment (api/comments#update)
- [ ] `DELETE` `/api/comments/comment_id` - delete comment (api/comments#destroy)