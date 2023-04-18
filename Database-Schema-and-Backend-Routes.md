## Database Schema
![Database Schema](https://user-images.githubusercontent.com/110356602/232735324-590f5ee6-0ae1-44b9-9830-9d69dd232e33.png)


## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Assets
`GET /api/assets/`
* Return the information of all assets

`GET /api/assets/:id`
* Return the information of one asset

`POST /api/assets/`
* Create a new asset

`PUT /api/assets/:id`
* Update an asset

`DELETE /api/assets/:id`
* Delete an asset

### Watchlists
`GET /api/lists/`
* Return the information of all watchlists

`GET /api/lists/:id`
* Return the information of one watchlist

`POST /api/lists/`
* Create a new watchlist

`PUT /api/lists/:id`
* Update the watchlist

`DELETE /api/lists/:id`
* Delete a watchlist

`POST /api/lists/:id/add`
* Create a new stock in watchlist

### stock

`DELETE /api/stocks/:id`
* Delete a stock in watchlist
