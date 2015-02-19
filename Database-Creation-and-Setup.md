Before following these steps make sure that you have pulled the latest commits.

1. Make sure the the docker containers are running `sudo fig up -d`
2. Install the postgresql client `sudo apt-get install postgresql-client-9.3`
3. Make sure that the database for the application was created successfully. You should be able to access the database via the client. `psql -h localhost -p 5432 -U postgres -d app`
4. If the previous command succeeds then exit (`\q`) and skip to step 7.
5. Assumming the error was related to the database "app" not being created. Connect to the database server using: `psql -h localhost -p 5432 -U postgres -d postgres`
6. You should now be presented with the following prompt: `postgres=#`. Create the app database `CREATE DATABASE app TEMPLATE template_postgis;`
7. Quit the database client: `\q`
8. Now get your database up to date with the correct schema. `sudo fig run web python geolocator/run.py db upgrade`
9. Make sure that you have the shell tool cUrl installed so that the sources can be downloaded. `sudo apt-get install curl`
10. Now run the database import script to get all location data. `cd db/imports && sh getsources.sh`
11. Once the process is done running, the data should be imported to the app table and ready for use.