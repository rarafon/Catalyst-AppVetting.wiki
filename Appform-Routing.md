# Appform.js Routing File
## Table of Contents
* [Routing Spec](#routing-h2)
* [Requests](#requests-h2)
* [Additional Functions](#add-func-h2)

## <a name="routing-h2">Routing appform.js through '/application/'</a>
JS File: '/routes/appform'

Path: '/application/'

## <a name="requests-h2">Requests</a>
> **GET '/add'**

Renders applicationform.hbs, which is the application form that people use to sign up for the program.

> **GET '/success'**

Renders to applicationsuccess.hbs, the success page.

> **GET '/show'**

Loads all Application model (still unclear what that is or where it's being access from). Renders rest-list and basically gives it dummy data.

> **GET '/show-all'**

Loads all Application model (comments say documentas) and returns it as JSON.

> **GET '/helper-last-name'**

Uses Application.findLastName and then returns result as JSON.

> **POST '/insert_user'**

Logs to console some values, but doesn't do anything.

## <a name="add-func-h2">Additional Functions</a>
Contains a copy of function
* isLoggedIn