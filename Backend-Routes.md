# Backend Routes
## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints

### Users
* `GET / api/users` - user index page
* `GET / api/users/:userId/:username` - user show page
* `POST / api/users/signup` - user sign up page

### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Questions
* `GET / api/questions` - questions index page
* `GET / api/questions/:questionId/:title` - question show page
* `POST / api/questions/ask` - new question
* `PATCH / api/posts/:questionId/edit` - edit/update question

### Answers
* `GET / api/questions/:questionId/:title/:answerId` - current user's answer show page. It displays the page where user's answer is displayed
* `PATCH / api/posts/:answerId/edit` - edit/update answer
* `POST / api/questions/:questionId/:title` - new answer (nested on show question page)

### Comment
All actions for comments are nested on question show pages
* `GET / api/questions/:questionId/:title` - question show page