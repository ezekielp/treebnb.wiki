Our components are organized as follows:

* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/users/:userId`
    * `ProfileComponent`
        * `BookingComponent`
* `/treehouses`
    * `TreehouseIndex`
        * `TreehouseIndexItem`
            * `BookingForm`
            * `ReviewForm`
            * `ReviewIndex`
                * `ReviewIndexItem`
* `/treehouses/new`
    * `TreehouseForm`
* `/treehouses/:treehouseId`
    * `TreehouseShow`
 * `/treehouses/:treehouseId/edit`
    * `TreehouseForm`