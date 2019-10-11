Components are organized as listed below:
* Root
  * App
    * Navigation Bar
    * (Main Component)
    * Footer
***
Routes (defined in App) will render components via the Main Component as listed below:
* /
  * If logged out: Home (About / Browse & view reviews / Sign-Up / Sign-In )
  * If logged in: Home ( Books & Shelves / Write reviews / Sign-Out)
* /sign_in
  * SessionForm
* /sign_up
  * SessionForm
* /search
  * Display user search results
* /genres/:subject
  * Displays a subject-based search result 
* /users/books/:userId
  * If logged in: user homepage
  * Read-only view of other users' homepages
  * Shows specific user's books, bookshelves, and reviews
* /books/show/:bookId
  * Book profile page w/ ratings and reviews
  * Shows user data/status if logged in