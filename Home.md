User story: Admin login page(login url: /admin)
>  Assumption: As an admin
 Stories: 
- I can enter user name and mail id in the respective text fields
- When I click "login" button, I will be redirected to admin page
- If the mail id is not valid, I will be asked to provide valid mail id and then I can login.
  

User story: Admin page
 > Assumption: As an admin
 Stories:
- I can see the list of available quizzes               
- I can create new quiz by clicking add new button
- I will be able to see new quiz form and add questions, answers
- When I click one of the available quizzes, I can edit and delete the questions and answers by clicking edit or delete
- On clicking "edit" button, form with already available details will be displayed, which I can edit and click "update" button
- After clicking update, edited details will be updated and I will be redirected to the page with list of available quizzes
- The "delete" button will be in the right side for each question.
- On clicking it, the particular question will be deleted.
- "logout" button will be available in the bottom right corner 
- When I click "logout", I will be redirected to login page

User story: User log in page
> Assumption: As a guest user
Stories:
- I will not be able to login as I'm not a registered user.
- "Sign in" link will be below login text fields
- When I click sign in, I will be redirected to the user sign in page

> Assumption: As a registered user
Stories:
- I can login using name and mail id
- If the mail id is not valid, I will be asked to provide valid mail id that I already used for sign in 
- After login, I will be redirected to the quiz lists page


User story: User sign in page 
> Assumption: As a guest user 
Stories:
- I can sign in using name and mail id
- If the mail id is not valid, error message will be displayed to provide valid mail id
- After clicking "sign in" button, I will be redirected to the starting page of quiz 


User story: Quiz lists page
> Assumption: As a registered user
Stories:
- I will be able to see the available quizzes
- On clicking a particular quiz, I will be redirected to starting page


User story: Starting page
> Assumption: As a registered user
Stories:
- I will be provided with "start quiz" button and "logout" button. 
- On clicking "start" button, I will be redirected to the quiz page 
- On clicking "logout" button, I will be redirected to user log in page


User story: Quiz page
> Assumption: As a registered user
Stories:
-I can see list of questions with options
-I can see the number of question in which I am now
-I will be provided with a "submit" button.
-I can be able to see the score page after clicking submit.


User story: Score page
> Assumption: As a registered user
Stories:
- I can be able to see score of my last quiz.
- I will be provided with "leaderboard", "log out" and "start new quiz" button. 
- On clicking "logout", I will be redirected to user log in page
- On clicking "start new quiz", I will be redirected to the starting page of quiz
- On clicking "leaderboard", I can see the first five highest scores. 



  
