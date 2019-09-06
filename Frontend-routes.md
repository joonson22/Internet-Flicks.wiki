## Frontend Routes
Our components are organized as follows:

  * `Root`
    * `App`
      * `NavBar`
      * `RootComponent`
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
  * `/`
    * `Splash`
  * `/login`
    * `SessionForm`
  * `/signup`
    * `SessionForm`
  * `/users/:userId`
    * `ProfileComponent`
  * `/users/:userId/myList`
    * `MyListIndex`
      * `MyListIndexItem`
 * `/users/:userId/myList/edit`
      * `MyListForm`
  * `/movies/:movieId`
    * `MovieShow`
  * `/movies`
    * `MovieIndex`
      * `MovieIndexItem`
***
