#Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

##Questions

* Will the user enter a username or an email address to login?
  *User will login via either username or email
* What routes will be used for login?
  * User will login via `/login` route
* Where should the user be redirected after login?
  * User will be redirected to the `/` homepage
* What happens if the user doesn't exist yet?
  * Display the message `Oops! Invalid login, please try again.`
* What happens if the user enters the wrong password?
  * Display the message `Oops! Invalid login, please try again.`
* Should this story include allowing a user to reset their password?
  * Not yet -- maybe in a future story

##Acceptance Criteria

1. Given that I'm a logged-out user and
  * When I'm on the `/login` route
  * Then there will be a login form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message `Oops! Invalid login, please try again.`
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message `Oops! Invalid login, please try again.`
4. When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
  * Then I will be redirected to the homepage at the / route.
5. Given that I am a logged-in user
  * When I refresh the homepage at the / route
  * Then I will still be logged in
6. Given that I am a logged-out user
  * When I try to navigate to the homepage at the / route
  * Then I will be redirected to the /login route