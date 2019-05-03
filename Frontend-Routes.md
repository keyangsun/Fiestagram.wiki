Components organization: 
* `Root`
  * `App`
    * `NavBar`
    * (variable component)
    * `footer`

A variable component is render depending on following defined routes: 
* `/`
* `/signin`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/home`
  * `PostIndex`
    * `PostIndexItems`
* `/users/:userId`
  * `UserIndex`
    * `UserProfileHeader`
    * `UserIndexItems`
* `/users/:userId/edit`
  * `UserForm`
* `/posts/new`
  * `PostForm`
* `/posts/:postId`
  * `PostShow` - Modal
* `/posts/:postId/edit`
  * `PostForm` 