#First time usage
* [Setup initial user](https://github.com/rhansma/uva-goalsetting/wiki/Application-initialization#setup-initial-user)
* [Environment variables](https://github.com/rhansma/uva-goalsetting/wiki/Application-initialization#environment-variables)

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
There are a number of environment variables available for configuration of the LRS and the mail server. Environment can be set by using the following command:

    export ENV_VARIABLE_NAME=ENV_VARIABLE_VALUE

**Required settings**

Below are the required settings.

    LRS_ENDPOINT: url_to_lrs
    LRS_USERNAME: username_for_lrs_access
    LRS_PASSWORD: password_for_lrs_access
    MAIL_HOST: mail_server
    MAIL_PORT: mail_server_port
    MAIL_USERNAME: mail_server_username
    MAIL_PASSWORD: mail_server_password
    MAIL_FROM: mail_from_address
    APP_URL: url_of_the_application

**Optional settings**

Below are some optional settings, with their default values. Setting them will override the default value.

    REMINDER_TIME: 96 || reminder_time_before_expiry // in hours
    TINCAN_CREATED: 'http://adlnet.gov/expapi/verbs/created' || valid_tincan_url
    TINCAN_COMMITTED: 'http://activitystrea.ms/schema/1.0/accept' || valid_tincan_url
    TINCAN_COMPLETED: 'http://activitystrea.ms/schema/1.0/complete' || valid_tincan_url
    TINCAN_ABORTED: 'http://activitystrea.ms/schema/1.0/cancel' || valid_tincan_url
    TINCAN_UPDATED: 'http://activitystrea.ms/schema/1.0/update' || valid_tincan_url
    TINCAN_LOGIN: 'https://brindlewaye.com/xAPITerms/verbs/loggedin/' || valid_tincan_url
    TINCAN_VIEW: 'http://id.tincanapi.com/verb/viewed' || valid_tincan_url
    TINCAN_APPROVED: 'http://activitystrea.ms/schema/1.0/approve' || valid_tincan_url
    TINCAN_RATING: 'http://id.tincanapi.com/verb/rated' || valid_tincan_url