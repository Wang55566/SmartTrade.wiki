# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter first name, last name, email address, and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, including no inputs in any input boxes and invalid email address.
    * Inputs will be repopulated to the form after validations fail.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, including no inputs in any input boxes or email and password do not 
      match.
      * Inputs will be repopulated to the form when validations fail.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to `/Home` page.
      * So that I can easily log out to keep my information secure.



## Assets (stocks owned by user)

### Create Assets (Purchase)

* As a logged in user, I want to be able to create new assets (Purchase stocks).
  * When I'm on the `/stock/:id` page:
    * I can click 'buy' button to post new assets.
      * So that I can make purchases of this stock.

### View Assets

* As a logged in _or_ logged out user, I want to be able to view my all assets.
  * When I'm on the `/main` page:
    * I can view my all assets, including shares, ticker symbol, and its current market price.
      * So that I can read and consider which stocks I want to buy or sell.

* As a logged in _or_ logged out user, I want to be able to view my assets on individual stock.
  * When I'm on the `/stock/:id` page:
    * I can view my asset on the stock, including shares, ticker symbol, average cost, and its current market price.
      * So that I can read and consider whether I want to buy or sell this stock.


### Updating Assets

* As a logged in user, I want to be able to edit my current assets (buy or sell my assets).
  * When I'm on the `/stock/:id` pages:
    * If I already own the assets, I can click 'buy' or 'sell' button to edit shares and average cost in asset (buying or selling the stock).
      * So that I can adjust my investment in stocks.

### Deleting Assets (Sell)

* As a logged in user, I want to be able to delete my assets (sell everything on one stock).
  * When I'm on the `/stock/:id` pages:
    * I can click 'sell' button to delete an asset.
      * So that I can have more available cash.



## Watchlists

### Create Watchlists

* As a logged in user, I want to be able to create new watchlists.
  * When I'm on the `/main` page:
    * I can create new Watchlist.
      * So that I can keep tracking my favorite stocks.

### View Watchlists

* As a logged in _or_ logged out user, I want to be able to view my all watchlists.
  * When I'm on the `/main` page:
    * I can view my all watchlists with their names.
    * When I click on one of them, drop down menu shows all stocks in the watchlist, including ticker symbols and market prices.

### Updating Watchlists

* As a logged in user, I want to be able to update watchlists.
  * When I'm on the `/main` pages:
    * I am able to change name of watchlist.
  * When I'm on the `/stock/:id` pages:
    * I am able to add a stock to a watchlist
    * so that I know the change of price on the stock.

### Deleting Watchlists

* As a logged in user, I want to be able to delete watchlists.
  * When I'm on the `/stock/:id` pages:
    * I can click on the watchlist and delete it,
      * So that I can remove it when it is not needed anymore.

