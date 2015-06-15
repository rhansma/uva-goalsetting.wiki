# Prepare server
The server must be prepared to run the app. The installed software is listed below:
* MongoDB 3.0
* NodeJS 0.12.4
* PM2
* Grunt

## MongoDB
The MongoDB is fairly straightforward and perfectly explained at the website of MongoDB itself (http://docs.mongodb.org/manual/installation/). In short the installation consists of adding the MongoDB repo and running `sudo [yum/apt-get] install mongodb-org`. Below is an example repo-file for CentOS.
        [mongodb-org-3.0]
        name=MongoDB Repository
        baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
        gpgcheck=0
        enabled=1

## NodeJS
NodeJS must be built from source, below is a full guide. For more information please check out: https://www.digitalocean.com/community/tutorials/how-to-install-and-run-a-node-js-app-on-centos-6-4-64bit

    yum -y update
    yum -y groupinstall "Development Tools"
    cd /usr/src
    wget http://nodejs.org/dist/v0.12.4/node-v0.12.4.tar.gz
    tar zxf node-v0.12.4.tar.gz
    cd node-v0.12.4
    ./configure
    make
    make install

## PM2
Pm2 is used to start the app with and keep it running after closing the SSH-session. It can be installed with NPM which comes with NodeJS.
        npm install -g pm2

## Grunt
Grunt is for building the application and serving it during development. This packages can also be installed using NPM. 
        npm install -g grunt-cli