
### Browser Support
* currently only the Chrome browser is supported by Bitnobi.

### Signup
A new user can signup to the Bitnobi system simply by navigating to the Bitnobi home page (e.g. https://my-server-name.com/) clicking on the "Create one here" link on the login page and selecting "Sign Up" from the menu. 
A freshly "signed up" user initially has no access to Bitnobi functions and can only update their profile and change their password and not much more. A new user needs to contact the Bitnobi "admin" user for their organization to do the following steps:
* set the user attributes, 
* create a new policy that matches those user attributes if such a policy does not already exist, and 
* if a new policy was created, use the Admin > Policy Resources Management function to edit and assign which resources that policy will activate. 
The new user will then need to sign in again to get access to assigned Bitnobi resources.

### Multiple Browser Tabs
You can open another tab (or window) on your browser and direct that to Bitnobi as well so that you can run 2 or more sessions. When you do so, the new tab will use the Bitnobi JSON Web Token (JWT) to automatically authenticate you without needing into signin again. If you signout of one of the tabs, the Bitnobi JWT becomes invalidated and you are signed out of all the browser tabs running Bitnobi sessions. 

Signing in with two separate user IDs on two separate tabs of the same browser is not allowed.

### Signing in on Multiple Devices
Bitnobi restricts a specific userid to be signed into only one device at at time. The most recent signin session will have its JWT refreshed, and all the other sessions for that user are invalidated. The next action on an invalidated session will redirect the user the signin screen. 

### Use of Email, Forgot Password
The "Email" entry in your profile is used primarily for the "forgot password" function. If you go to the Signin page an press "forgot password" it will send a reset link to the email specified in the user's profile. Email notifications as also sent to the admin user whenever a new user signs up. 

Note that Bitnobi needs to be configured to access an email transfer service like AWS SES or SendGrid. Bitnobi also supports basic SMTP services like Postfix.

### Password Lockout
If a user attempts to sign in with a wrong password for 4 times then that account will be locked out. The user will receive an email notice of this situation and all subsequent signin attempts will fail.

The "forgot password" function can be used to unlock the account.

The number of attempts before lockout can be configured by the Bitnobi operator.
