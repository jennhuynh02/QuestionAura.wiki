# Routes

(...work in progress :))
### Main
- [ ] `/` - Navigation bar
* _main container_


- [ ] `/login` Login page
* _login session (container)_
* _login form (component)_


- [ ] `/signup` Signup page
* _signup session (container)_
* _session form (component)_


### Feed
- [ ] `/dashboard` Dashboard/Homepage

* - [ ] `/questions/index`. -Question(s)
* - [ ] `/question/:question_id`  -Question
 * - [ ] _Answers Index_   -answers
 * - [ ] _Answers Index Item Container_  -answer
 * - [ ] _Answers Index Item Comments Container_  -comments
 * - [ ] _Answers Index Item Comments Form_  -comment form



### Question
- [ ] `/questions/new` Ask a question
* _question container (createQuestion action)_
* _question form (component)_

- [ ] `/questions/:question_id/edit` QuestionForm Container 


### Answer
- [ ] `/answers/new` Answer a question
* _answer container (answerQuestion action)_
* _answer form (component)_


- [ ] `/answers/:answer_id/edit` Answer Form Container


### Profile
- [ ] `/users/:user_id` Profile page
* _user show page_


- [ ] `/users/:user_id/questions` User's questions
* _user show page (including all questions posted)_


- [ ] `/users/:user_id/answers` User's answers
* _user show page (including all answers to other users' questions)_


- [ ] `/users/:user_id/edit` Edit profile information
* _profile container_
* _profile edit form_