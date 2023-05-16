# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, profile picture, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a the landing page.
      * So that I can easily log out to keep my information secure.

## Games

### Viewing Games

* As a user, logged in or not logged in, I should be able to see a list of games on the sites landing page as well as some featured games. Each game should be able to be clicked on and will redirect me to the individual games page.
    * Individual game page, if not logged in, should show:
        * Game details including name, description, price, image(s).
        * Reviews(newest first)
        * Add to cart option that when clicked should prompt user to login/signup.
    * Individual product page, when logged in, should show same as not logged in but allow product to be added to user's cart and add review option(if not already reviewed).

## Reviews

### Create Review

* As a logged in user, I want to be able to be able to add a review to a game.
    * Review will require:
        * Description
        * Recommended(boolean)
    * After creation, user should see new review populated on reviews list.

### Viewing Reviews

* As a logged in user, the reviews list on a game page will always show the user's reviews, if they left one, at the top and the rest of the reviews will be from newest to oldest.
* If not logged in, it will show the reviews from newest to oldest. 
* An average rating of all reviews will also be shown as either mostly positive, mixed feelings, or mostly negative, on the page with the number of reviews in parenthesis. 

### Updating a Review

* As a logged in user and creator of the review, user's review will have an update button on the review.
    * When update button is clicked, the form will open with previous review information already populated.
        * Once updated, user will redirected to product page and the user review will be updated with new info.
        * Product average rating will also be updated if necessary. 

### Delete a Review

* As a logged in user and creator of the review, user's review will have an delete button on the review.
    * When the delete button is clicked, a confirmation popup modal will open that will have a yes or no option to delete review
        * If no is clicked, nothing will happen to review and modal will close.
        * If yes is clicked, user will be redirected to product page and review will be deleted from reviews list.


## Shopping Cart

### Viewing Shopping Cart

* As a logged in user, the user's shopping cart should persist on each page with number of items in cart.
    * If cart is clicked, user will be redirected to their shopping cart. 
        * In the shopping cart, a list of games that have been added to the cart will be shown.
            * Each game will have the games name and include the price of the game.
                * Each game will also have a delete button to remove the game from shopping list. When clicked game will be deleted from cart and shopping cart page re-rendered to not show deleted game.

### Add Items

* As a logged in user, I want to be able to add a game to my cart for purchase.
    * Individual games will have an add to cart button that when clicked will add the game to the cart.
    * After adding the item to the cart, I should be redirected to my cart where I have the options to checkout or continue shopping.
        * If I continue shopping, I should be redirected to homepage.

### Checkout

* There will be total price for all games on the page and an option to checkout.
    * On checkout, I should be prompted to confirm my checkout process with a total number of items and a total price. If yes to checkout, cart will clear all items.
        * All games that checkout will also be added to the user's library.

## User Library

### Viewing Library

* As a logged in user, I should be able to view my library that will have a list of games that I have purchased.
    * There will be two viewable list on my library page, either installed or not installed games.
        * Installed games will include games I have purchased and that I installed on my computer.
        * Not installed games will include games that I have purchased and have either uninstalled them or not installed them yet.
    * This page will default to my installed games but uninstalled tab will have most recent purchase game first in case I want to install that game right after purchase.

### Creating Library 

* As a logged in user, I should be able to purchase games and that purchase should add those games to my library.
    * Immediately after purchase the game(s) should be viewable in my library page in the uninstalled tab.

### Updating Library

* As a logged in user, I should be able to see all of my purchased games in my library.
    * On the installed tab, each game should have the option to uninstall that game from my computer and on uninstall, it should be moved to my uninstalled tab.
    * On the uninstalled tab, each game should have the option to install that game to my computer and on install, it should be moved to my installed tab.

### Delete from Library

* As a logged in user, I should be able to delete a game from my library that I no longer want.
    * On delete, I should be prompted and told that if I delete this game, it will be removed from my account and will only be able to be accessed by purchasing the game again.
        If confirmed, game will no longer exist in my library and be able to be purchased again on the individual game page.