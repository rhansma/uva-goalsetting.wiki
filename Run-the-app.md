# Running the application
After installation of the required software the app can simply be started with the commands listed below. All commands should be ran from the root of the app-directory, the cloned folder.

    // Install the used dependencies and build the application
    npm install
    grunt build

    //Start normal production environment
    export NODE_ENV=production
    forever start server.js

    // Start secure environment
    export NODE_ENV=secure
    forever start server.js