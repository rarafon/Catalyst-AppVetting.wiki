# Appform.js Routing File
## <a name="appformjs-h2">Routing appform.js through '/application/'</a>
JS File: '/routes/appform'

Path: '/application/'

## Requests
> GET '/add'

Renders applicationform.hbs, which is the application form that people use to sign up for the program.

> GET '/success'

Renders to applicationsuccess.hbs, the success page.

> GET '/show'

Loads all Application model (still unclear what that is or where it's being access from). Renders rest-list and basically gives it dummy data.

> GET '/show-all'

Loads all Application model (comments say documentas) and returns it as JSON.

> GET '/helper-last-name'

Uses Application.findLastName and then returns result as JSON.

> POST '/insert_user'

Logs to console some values, but doesn't do anything.

## Additional Functions
Contains a copy of function
* isLoggedIn