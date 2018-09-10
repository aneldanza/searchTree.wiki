# Backend Routes
## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints

### Users
* `GET / api/users` - user index page
* `GET / api/users/:user_id/:username` - user show page
* `POST / api/users/signup` - user sign up page

### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Questions
* `GET / api/questions` - questions index page
* `GET / api/questions/:question_id/` - question show page
* `POST / api/questions/ask` - new question
* `PATCH / api/posts/:question_id/` - edit/update question

### Answers
* `GET / api/questions/:question_id/:answer_id` - current user's answer show page. It renders the page where user's answer is displayed
* `POST / api/questions/:question_id/` - new answer (nested on show question page)
* `PATCH / api/posts/:answer_id/` - edit/update answer
### Comment
All actions for comments are nested on question show pages
* `GET / api/questions/:question_id/` - question show page