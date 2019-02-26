Components organized as follows:

* Root
    * App
        * NavBar
        * (main components go here)
        * Footer

The following routes are defined in App and will render components between NavBar and Footer.

* /
   * Splash
* /login
   * SessionForm
* /signup
   * SessionForm
* /products
   * ProductIndex
      * ProductIndexItem
         * CommentShowComponent
         * CommentForm
