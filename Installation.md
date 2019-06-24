## Prerequisites
Python3,MongoDB,Pip, virtualenv
### Install MongoDB
Please visit [MongoDB Source](https://github.com/mongodb/mongo/wiki/Build-Mongodb-From-Source) to build MongoDB from the source and start the MongoDB instance

### Clone repository
clone the repository using 
```sh
$ git clone https://github.com/gowtham06/ZenDesk
$ git checkout master
```

### Start and Insert records into the MongoDB instance
#### Mac OX
```sh
$ brew services start mongodb
$ mongoimport --db zendesk --jsonArray --collection users --file DockerFiles/mongo/Data/users.json
$ mongoimport --db zendesk --jsonArray --collection organizations --file DockerFiles/mongo/Data/organizations.json
$ mongoimport --db zendesk --jsonArray --collection tickets --file DockerFiles/mongo/Data/tickets.json
```
You should be able to see the following.

```sh
Successfully started `mongodb` (label: homebrew.mxcl.mongodb)
2019-06-24T18:20:24.691-0400	connected to: localhost
2019-06-24T18:20:24.915-0400	imported 75 documents
2019-06-24T18:20:52.872-0400	connected to: localhost
2019-06-24T18:20:53.136-0400	imported 26 documents
2019-06-24T18:21:20.954-0400	connected to: localhost
2019-06-24T18:21:21.156-0400	imported 200 documents
```
### Create virtualenv
```sh
$ virtualenv env
$ source env/bin/activate
```
### Install all the python packages
```sh
$ pip install -r app/requirements.txt
```

## To start the command line application
```sh
$ cd app/
$ python command_line_app.py 
```
You should be able to see the following
```sh
Welcome to Zendesk Search
Type 'quit' to exit at any time, Press 'Enter' to continue
```

