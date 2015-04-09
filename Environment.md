# Environment Documentation
Currently this application must be run on Linux, either native or within a virtualized environment.

## Dependencies (Install These Items)
- Install docker. [docker.com](http://docker.com) Follow the directions provided for the target system.
- Install Python. (If it hasn't been already)
- Install pip. 
- Install fig with `sudo pip install -U fig`

## Setting up the application
Follow the steps below to set up the application.

1. Clone the repo. `git clone https://github.com/gios-asu/text-geolocator.git`
- Go into the cloned repo's folder `cd text-geolocator`
- Build the images `sudo fig build`
- Set up the database according to the details outlined on this page https://github.com/gios-asu/text-geolocator/wiki/Database
- Start the docker containers and development environment. `sudo fig up -d`
- Verify that everything started up ok. `sudo fig ps`

## Docker
Most of the environment details are contained within the Docker containers and to interact with them, commands must be either ran through the [Docker API](https://docs.docker.com/userguide/usingdocker/) or [Fig API](http://www.fig.sh/cli.html). The code however is stored in a shared folder, so source based changes will take effect immediately in most cases.

## Database access
The database is accessible from the host system on development environment. By install installing a PostgreSQL client, the database can be accessed at port `5432`.

For Example follow these steps to log onto the database

1. `sudo apt-get install postgresql-client`
- `psql -h localhost -p 5432 -U postgres -d app`

## Flask application
The flask application is accessible from the host system on development as well. The application is available at port `5000` and is running the default Flask development server.

## Travis CI
The application has continuous integration support through Travis CI. More details can be found [here](http://docs.travis-ci.com/) to configure the integration script (`.travis.yml`)