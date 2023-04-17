# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter first name, last name, email address, and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, including no inputs in any input boxes and invalid email address.
    * All inputs will be repopulated to the form when validations fail.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, including no inputs in any input boxes or email and password do not 
      match.
      * All inputs will be repopulated to the form when validations fail.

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