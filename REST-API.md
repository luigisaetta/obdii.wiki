I have added a "just enough" REST API, written in Python, to give access to data registered for a trip.

Some data are saved in the MySQL DB, some data are calculated on-the-fly.
API is written in Python, with Flask, and will be running in a dedicated Docker container, hosted in the MSA backend.

[app.py](https://github.com/luigisaetta/obdii/blob/master/app.py) is the main file
 