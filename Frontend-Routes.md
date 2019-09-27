[Home](https://github.com/kkossally/Hoppd/wiki/Home)

The components nest in the following manner:
* Root
  * App
    * NavBar
    * Main Component
    * Footer

The following routes will render the main component and all of its constituent parts:
* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /review-feed
  * CheckinIndex
    * CheckinIndexItem
* /beers/new
  * BeerForm
* /beers/:beerId
  * BeerShow
* /beers/:beerId/checkin
  * CheckinForm