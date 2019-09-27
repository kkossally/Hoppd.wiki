[Home](https://github.com/kkossally/Hoppd/wiki/Home)

## HTML
* GET / StaticPagesController#root

## API Endpoints

### Beers
* GET /api/beers - returns relevant beers (filtered by params)
* GET /api/beers/:id - returns a particular beer
* POST /api/beers - creates a beer
* PATCH /api/beers/:id - edits beer information
* DELETE /api/beers/:id - deletes a beer

### Users
* POST /api/users - sign up
* GET /api/user - returns displays the user's profile page

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Breweries
* GET /api/breweries - returns relevant breweries (filtered by params)
* GET /api/breweries/:id - returns a particular brewery

### Check-ins
* GET /api/checkins - returns relevant check-ins (filtered by params)
* POST /api/checkins - creates a new check-in
* PATCH /api/checkins/:id - updates a check-in
* DELETE /api/checkins/:id - deletes a check-in