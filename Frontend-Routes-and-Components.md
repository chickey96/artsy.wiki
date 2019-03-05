Components organized as follows:

* `Root`
    * `App`
        * `Modal`
           * `SessionForm`
        * `NavBar`
           * `Search`
           * `Directory`
        * (main components go here)
        * `Footer`

The following routes are defined in App and will render components between NavBar and Footer.

* `/`
   * `Splash`
* `/products`
   * `ProductIndex`
* `/products/:productId`
   * `ProductShow`
      * `CommentShowComponent`
      * `CommentForm`
