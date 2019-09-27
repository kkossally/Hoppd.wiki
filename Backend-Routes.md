## HTML
* GET / StaticPagesController#root
## API Endpoints
### Users
* GET /api/users - returns the user information of a displayed checkin
* POST /api/users - sign up
### Session
* POST /api/session - log in
* DELETE /api/session - log out
### Beers
* GET /api/beers - returns relevant beers (filtered by params)
* GET /api/beers/:id - returns a particular beer
* POST /api/beers - creates a beer
* PATCH /api/beers/:id - edits beer information
* DELETE /api/beers/:id - deletes a beer
### Breweries
* GET /api/breweries - returns relevant breweries (filtered by params)
* GET /api/breweries/:id - returns a particular brewery
### Checkins
* GET /api/checkins - returns relevant checkins (filtered params)
* POST /api/checkins - creates a new checkin
* PATCH /api/checkins/:id - updates a checkin
* DELETE /api/checkins/:id - deletes a checkin
