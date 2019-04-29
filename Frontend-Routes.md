Components organization: 
* `Root`
  * `App`
    * `NavBar`
    * (variable component)
    * `footer`

A variable component is render depending on following defined routes: 
* `/`
* `/signin`
  * `sessionForm`
* `/signup`
  * `sessionForm`
* `/feed`
  * `PostIndex`
    * `PostIndexItems`
* `/users/:userId`
* `/users/:userId/edit`
* `/posts/new`
* `/posts/:postId`
* `/posts/:postId/edit`