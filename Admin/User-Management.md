### Creating a New User
* a user can create his/her own Bitnobi account by going to the main Bitnobi page, pressing the "Create one here" link and filling in the profile details. 
* alteratively the admin user can do this on the user's behalf and the email them with the new userid. The new user can then use the "forgot password" link to reset their password.
* each time a new user is create, an email is sent to the admin user.

### Authorizing a New User
A freshly "signed up" user initially has no access to Bitnobi functions and can only update their profile and change their password and not much more. The admin user needs to do the following steps:

1. set the user attributes. The admin needs to navigate to the "Admin > User Attributes Management" page then click "Options" beside the target user, and select "Edit". Assign appropriate attributes and values for the new user and press "Save".
2. create a new policy that matches those user attributes if such a policy does not already exist, and
3. if a new policy was created, use the "Admin > Policy Resources Management" function to edit and assign which resources that policy will activate. The new user will then need to sign in again to get access to assigned Bitnobi resources.

### Enable/Disable an existing User
* in the "Admin" section, go to the "User Attributes Management" page,
* click "Options" beside the target user, then select or unselect the "Enabled" checkbox
* when a user is "disabled", Bitnobi will reject that user's login requests, but continue to retain all the user's workflows, policies, result sets, etc. As soon as the user is "enabled" again all of this work is then available to the user. 