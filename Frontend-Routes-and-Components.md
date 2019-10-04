Components are organized as listed below:
* Root
  * App
    * Navigation Bar
    * (Main Component)
    * Footer
***
Routes (defined in App) will render components via the Main Component as listed below:
* /
  * If logged out: Home (About / Browse / Sign-Up / Sign-In )
  * If logged in: Home (Feed / Currently Reading / 
* /user/sign_in
  * SessionForm
* /user/sign_up
  * SessionForm
* /user/show/:userId
  * If logged out: displays random user profile w/ sign-in prompt
  * If logged in: shows specific user profile (current user and other users)
* /genres
  * Browse - Genre Index page
* /genres/genre
  * Genre Profile page
* /author/show/:authorId
  * Author Profile page
* /book/show/:bookId
  * Book Profile page
* /review/list/:listId
  * My Books & BookShelves