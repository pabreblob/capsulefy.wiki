Our populate scripts are located inside capsulefyweb/capsulefyweb/fixtures.

At this moment, we are only using fix1.json to populate the database

Steps to populate the database with testing data:
* Make migrations and migrate if necessary
* To reset all the data in the database before populating, from the command line execute **python manage.py flush** and
answer yes when prompted.
* To load the testing data, execute from the command line **python manage.py loaddata NAME_OF_POPULATE_SCRIPT**, which in this case is fix1.json
