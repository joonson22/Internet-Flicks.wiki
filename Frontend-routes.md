## Frontend Routes
Our components are organized as follows:

  * Root
    * App
      * NavBar
      * (main component goes here)
      * Footer
The following routes, defined in App, will render components between NavBar and Footer.

  * /
    * Splash
  * /login
    * SessionForm
  * /signup
    * SessionForm
  * /movies
    * MovieIndex
      * MovieIndexItem
  * /users/:userId
    * ProfileComponent
  * /users/:userId/myList
    * MyListIndex
      * MyListIndexItem
      * MyListIndexItemEdit
  * /movies/:movieId
    * MovieShow
***
