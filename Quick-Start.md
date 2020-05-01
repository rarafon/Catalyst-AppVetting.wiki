# Quick Start

## Prerequisites

You will need the following tools to run the express server:

* [Node.js](https://nodejs.org/en/)
* [MongoDB](https://www.mongodb.com/)
* [npm](https://www.npmjs.com/get-npm)

## Build the repo
Clone the repository locally

> git clone https://github.com/dandahle/Catalyst-AppVetting.git

Navigate to Catalyst-AppVetting 

> cd Catalyst-AppVetting

Use npm to install the packages and dependencies

> npm install

## Setup MongoDB & Create Account

Navigate to your MongoDB installation directory and start the server

> ./mongodb

Open a Mongo Shell

> ./mongo

Switch to the admin database to create an user account to login with from the Express server

> use admin

Finally create the admin user account

> db.createUser({user: [username], pwd: [password], roles: [ { role: 'userAdmin', db:'admin'} ] })

## Setup the environment variable
Change the `.env.template` file to `.env` and edit the file so that it now points to the username and password for the MongoDB account and an email and password for the login account for the application.
```
CATALYST_USER_EMAIL=username@email.com
CATALYST_USER_PASSWORD=password
DB_USERNAME=[username]
DB_PASSWORD=[password]
```

Run the create Admin user script which will create an user object in the database to login with using the email and password specified in the `.env` file.

> node ./script/createAdminUser

The file is in the script directory for closer inspection.

Finally, start the Express web server

> npm start