# Splash
* `GET /` (Display ALL Questions in an order)

# Log-in
* `GET /log-in` (render the form)
* `POST /log-in` (Sign in with appropriate fields/Authenticate)

# Sign-up
* `GET /sign-up` (Renders form)
* `POST /sign-up` (Storing the user in db after validating)

# Users (Profile)
* `GET /users/:id` (Show the user)
* `PUT /users/edit/:id` (Update user properties)
* `DELETE /users/edit/:id` (Delete user row)

# Questions
* `POST /questions` (Posts new question)
* `GET /questions/:id` (Get individual question by id)
* `DELETE /questions/:id` (Delete specific question by id)
* `PUT /questions/:id` (Edit question by id)
* `GET /questions/:filter` (Display all questions with provided search filter)

# Answers
* `POST /questions/:id/answers/` (Add new answer to question)
* `PUT /questions/:id/answers/:id` (edit answer to question)
* `DELETE /questions/:id/answers/:id` (Delete answer to question)
