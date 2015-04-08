# Deploying the system
Deploying the system should be fairly simple process, not much different from setting up the development environment. Each of the items below need to be uninstalled on the production system before

## Install These Items
- Install nginx or some other web server to handle the requests
- Install docker. [docker.com](http://docker.com) Follow the directions provided for the target system.
- Install Python. (If it hasn't been already)
- Install pip. 
- Install fig with `sudo pip install -U fig`

## Configuration
There isn't any specific configuration that needs to be done for the application. However the web server will need to be set up to handle the requests from the docker instance. Currently docker will be interfacing between the host and the container at port 8080, so it will be necessary to configure around that knowledge.

## Setting up the application
Follow the steps below to set up the application. There are some subtle differences between development and production, but the workflow is essentially the same.

1. Clone the repo. `git clone https://github.com/gios-asu/text-geolocator.git`
- Go into the cloned repo's folder `cd text-geolocator`
- Switch to the production branch `git branch production`
- Build the images `sudo fig build`
- Set up the database according to the details outlined on this page https://github.com/gios-asu/text-geolocator/wiki/Database
- Start the docker containers and development environment. `sudo fig up -d`
- Verify that everything started up ok. `sudo fig ps`