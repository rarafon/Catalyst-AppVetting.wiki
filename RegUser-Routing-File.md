# RegUser.js Routing File
## Routing regUser.js through '/user/'
JS File: '/routes/regUser.js'

Path: '/user/'

## Requests
> GET '/register'

Uses api.getUserRoles to get the user roles. Returns the newuserform.hbs to user.

> POST '/registeruser'

Uses api.postUser to create an user account

> GET '/userSuccess'

Renders '/' (?)

> GET '/userList'

Uses api.getUsers to get the users and then loads it into uselist.hbs.

> GET '/editUser'

Renders 'useredit.hbs'

> POSTS '/editUser'

Uses api.updateUser to update the user account and then runs res.json of the result.

> GET '/editUser'

Runs api.findUser to get an user account and then renders 'adminuseredit.hbs'

> POST '/editUser'

Runs api.updateUser to update user account and returns results as JSON.

> POST '/editUserRoles'

Checks that it's an admin account and then uses api.updateUserRoles to update the user role of an account. Returns as JSON.

> POST '/changePassword'

Uses api.updatePassword  to change the password for an account. 

> GET '/login'

Gets the login page 'userloginform.hbs'

> POST '/login'

Authenticates the account and redirects depending on results ('/' if success, login if failure).

> GET '/logout'

Logs the user with req.logout() and then redirects to the login page.

> USE '*”

Catches post requests.

## Additional Functions
Contains copies of functions
* isLoggedIn,
* isAdmin,
* isLoggedInPost