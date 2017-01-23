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
* Shows error when logging in user not exist
* Shows error when email is invalid

### with front end validations
* Validates if email is invalid
* Validates if fields are empty

## Home - sign up form
* Visit home page, shows registration form
* User can sign up, redirects user to **Work index** page
* Shows error when email is invalid
* Shows error when email has already been taken
* Shows error when password not matched
* Shows error when password length is less than 8 characters

### with front end validations
* Validates if email is invalid
* Validates if fields are empty
* Validates if password length is less than 8 characters
* Validates if email has already been taken