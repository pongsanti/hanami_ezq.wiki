Welcome to the hanami_ezq wiki!

# Authentication
* Logged in user can access **Work Index** page
* Non-logged in user accessing **Work Index** page result in **Log in** page
* Non-logged in user can access **Log in** page
* Non-logged in user can access **Sign up** page
* Logged in user accessing **Log in** page result in **Work index** page
* Logged in user accessing **Sign up** page result in **Work index** page
* Logged in user can **Log out**

## Home - log in form
* Visit home page, shows login form
* User can login, redirects user to **Work index** page
* Shows error when logging not exist
* Shows error when email is invalid

## Home - sign up form
* Visit home page, shows registration form
* User can sign up, redirects user to **Work index** page
* Shows error when email is invalid
* Shows error when email is already taken
* Shows error when password not matched
* Shows error when password length is less than 8 characters

### with front end validations
* Validates if email is invalid

# Authenticated required area
## Work
* Visit index page, shows 4 main menus

## Q Info
* Visit Q Info page, shows current Q number

## Q Ticket
* Visit Q Ticket page
 * Shows current Q number
 * Shows request ticket button

## Q Operator
* Visit Q Operator page - with logged in user
 * Shows current Q number
 * Shows current ticket request number
 * Shows 'next queue' button
 * Shows 'recall queue' button
* Visit Q Operator page - with non-logged in user
 * Shows login page

## Configuration
* Visit configuration page - with logged in user
 * Shows 'reset queue number' button
 * Shows 'reset ticket number' button
* Visit configuration page - with non-logged in user
 * Shows login page