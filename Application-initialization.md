#First time usage
* Setup initial user
* Environment variables

## Setup initial user
To use the app for the first time it is necessary to initialize the app with a default admin user, so this user can be used to make other people admin. This can be done using the provided script setup.js, see below for an example.

    export NODE_ENV=production
    node setup.js

The above commands will first set the used environment to production, else the development environment and database is used. After setting the environment the setup script is executed. This script produces similar output to the output below:

    Application loaded using the "production" environment configuration
    Admin user created
    Email: ###########
    Password: ###########

When using the provided credentials the user has admin rights and one is able to create other users and assign admin rights to other users.

## Environment variables