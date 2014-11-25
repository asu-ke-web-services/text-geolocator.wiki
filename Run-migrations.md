When a model has been changed then it is necessary to run a migration to keep the database schema in sync with the Python Object.

In order to log the change so that other developers can also update their schemas, run `sudo fig run web python geolocator/run.py db migrate`. This will log the changes an how to update the database schema accordingly.

In order to then apply those changes to the actual database, run `sudo fig run web python geolocator/run.py db upgrade`. This will update the database tables and schema to be in sync with the Python Objects.