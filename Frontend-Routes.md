[Home](https://github.com/kkossally/Hoppd/wiki/Home)

The components nest in the following manner:
* Root
  * App
    * NavBar
    * Main Component
    * Footer

The following routes will render the main component and all of its constituent parts:
* /
  * Splash (if not logged in)
  * review-feed (if logged in)
    * CheckinIndex
      * CheckinIndexItem

* /login
  * SessionForm

* /signup
  * SessionForm

* /beers/new
  * BeerForm

* /beers/:beerId
  * BeerShow

* /beers/:beerId/checkin
  * CheckinForm