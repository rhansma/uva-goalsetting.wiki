# Prepare server
The server must be prepared to run the app. The installed software is listed below:
* [MongoDB 3.0](https://github.com/rhansma/uva-goalsetting/wiki/Installation#mongodb)
* [NodeJS 0.12.4](https://github.com/rhansma/uva-goalsetting/wiki/Installation#nodejs)
* [Forever](https://github.com/rhansma/uva-goalsetting/wiki/Installation#forever)
* [Grunt](https://github.com/rhansma/uva-goalsetting/wiki/Installation#grunt)
* [Bower](https://github.com/rhansma/uva-goalsetting/wiki/Installation#bower)
* [Configure firewall](https://github.com/rhansma/uva-goalsetting/wiki/Installation#configure-firewall)

## MongoDB
The MongoDB is fairly straightforward and perfectly explained at the website of MongoDB itself (http://docs.mongodb.org/manual/installation/). In short the installation consists of adding the MongoDB repo and running `sudo [yum/apt-get] install mongodb-org`. Below is an example repo-file for CentOS.

    [mongodb-org-3.0]
    name=MongoDB Repository
    baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
    gpgcheck=0
    enabled=1

## NodeJS
NodeJS must be built from source, below is a full guide. For more information please check out: https://www.digitalocean.com/community/tutorials/how-to-install-and-run-a-node-js-app-on-centos-6-4-64bit.

Note: On Ubuntu the package is also available by using the package manager, but be careful that package is outdated. A very old version of nodejs will be installed, which will result in errors when installing the packages below.

    yum -y update
    yum -y groupinstall "Development Tools"
    cd /usr/src
    wget http://nodejs.org/dist/v0.12.4/node-v0.12.4.tar.gz
    tar zxf node-v0.12.4.tar.gz
    cd node-v0.12.4
    ./configure
    make
    make install

## Forever
Forever is used to start the app with and keep it running after closing the SSH-session. It can be installed with NPM which comes with NodeJS.

Note: I've found some issues when using an alternative to Forever (namely PM2), this program was introducing random 500 errors because of irretrievable sessions. 
    npm install -g forever



## Grunt
Grunt is for building the application and serving it during development. This package can also be installed using NPM. 

    npm install -g grunt-cli

## Bower
Bower is for managing and installing the used packages. This package can also be installed using NPM. 

    npm install -g bower

# Configure firewall
After installation of the software above the firewall must be set up to accept connections from port 3000/tcp, 80/tcp and 443/tcp. Port 80/tcp must be redirected to port 3000/tcp, this is where the application is running on. How this should be configured depends on the used firewall, I've listed some guides below.

* Iptables (http://www.systutorials.com/816/port-forwarding-using-iptables/)
* Firewall-D (http://www.certdepot.net/rhel7-get-started-firewalld/)