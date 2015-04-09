# Environment Documentation
Currently this application must be run on Linux, either native or within a virtualized environment.

## Dependencies (Install These Items)
- Install docker. [docker.com](http://docker.com) Follow the directions provided for the target system.
- Install Python. (If it hasn't been already)
- Install pip. 
- Install fig with `sudo pip install -U fig`

## Setting up the application
Follow the steps below to set up the application. There are some subtle differences between development and production, but the workflow is essentially the same.

1. Clone the repo. `git clone https://github.com/gios-asu/text-geolocator.git`
- Go into the cloned repo's folder `cd text-geolocator`
- Switch to the production branch `git branch production`
- Build the images `sudo fig build`
- Set up the database according to the details outlined on this page https://github.com/gios-asu/text-geolocator/wiki/Database
- Start the docker containers and development environment. `sudo fig up -d`
- Verify that everything started up ok. `sudo fig ps`