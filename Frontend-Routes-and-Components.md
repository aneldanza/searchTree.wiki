# Frontend Routes and Components
* `Root`
    * `App`
       * `NavBar`
       * (main component goes here)
       * `Footer`

The routes below will be displayed between `NavBar` and `Footer`

* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/questions`
   * `QuestionsIndex`
      * `QuestionIndexItem`
* `/users`
   * `UsersIndex`
      * `UsersIndexItem`
* `/users/:userId`
   * `ProfileComponent`
      * `PostsIndex`
         `PostIndexItem`
* `/questions/ask`
   * `QuestionForm`
* `/questions/:questionId/:title`
   * `QuestonShow`
* `/questions/posts/:questionId/edit`
   * `QuestionForm`
* `/posts/:answerId/edit`
   * `AnswerForm`




