The login flow uses the Facebook Account Kit to verify a user with SMS and the [Flowlist backend](https://github.com/oscarb/flowlist-backend) to sign up and login a user.

* [Account Kit](https://developers.facebook.com/docs/accountkit)
* [Parse](http://parseplatform.org/)

1. Adam initiates the phone number verification process in the client, the Android app
1. Account Kit is started and asks Adam for his phone number
1. Facebook sends a verification code by SMS to Adam which he enters
1. Account Kit verifies that the entered code matches the code sent from Facebooks servers
1. An authorization code is sent from Facebook servers to the app
1. The app sends the authorization code to the Flowlist backend
1. Flowlist backend passes the the authorization code to Facebook servers and gets a user access token back
1. The user access token is validated by sending it to Facebook and getting Account Kit account data back
1. The account data includes the phone number that Adam verified and a Facebook App ID which is verified
1. If no user is found with the phone number Flowlist backend will sign up the user with a random user name and a random password
1. If a user is found with the phone number then Flowlist backend will set a new password for the user and login the user serverside
1. After login/sign up, Flowlist backend will send the app a session token 
1. The app uses the session token to become that user, aka Adam is now logged in.