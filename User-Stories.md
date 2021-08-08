# User Stories

## Users

### Signup
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass
        * and repopulate the form with my valid entries (except my password).
        * and prompt me on which required fields I need to fill out.
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a `Demo User` button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

### Invoices
* As a logged in user, I want to go to a page where I can see all of my past invoices:
  * While on the all invoice page:
    * I can view my past invoices for information
    * Click a button to create a new invoice
    * Click a button that filters and shows me invoices that still have a balance
    * Click a button that filters and shows me all the invoices that are paid
    * Click on a invoice number and be taken to the individual invoice
  * While on the individual invoice page:
    * I can edit the invoice information
    * I can click a button to delete the invoice
    * I can preview the downloadable invoice
    * I can download the invoice in pdf format
    * I can add payment data
  * While on the invoice creation page:
    * I can add new client information
    * I can select previous client information to pre populate the invoice
    * I can create and add items to the invoice
    * I can preview the downloadable invoice

### Clients
* As a logged in user, I want to be able to navigate to a page where all my client related information is:
  * While on the client page:
    * I can view all previous clients information
    * I can click a button that directs me to a form that lets me add a client
    * I can click on a clients name that directs me to the individual client information page
  * While on the individual client page:
    * I can edit and update the client's information
    * I can click a button to delete the client

### Settings
* As a logged in user, I want to be able to navigate to a settings page:
  * While on the settings page:
    * I can update my business information


