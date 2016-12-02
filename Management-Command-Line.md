Management Command Line Openedoo
====================

## Create Module

this function to generate new module, if you need costumize module with your code use this function to add your own modul.

```
python manage.py create "_name"
```
will be auto generate module "_name"

## Migrating Database

Openedoo using alembic for management database. Its easy to migrate to your database, but please check **config.json** for your database (its support sqlite,mysql,postgresql) after _init_ please migrate your databae

#### Init DB
```
python manage.py db init
```

#### Migrate DB
```
python manage.py db migrate
```

#### Upgrade DB
```
python manage.py db Upgrade
```

The help command is used to provide information about other commands in your database

#### Help db command
```
python manage.py db --help
```

## Runserver 

default worker for openedoo (flask framework) using werkzeug, you can use gunicorn for high performance

#### Default Runserver on port 5000
```
python manage.py runserver
```
#### Run with gunicorn
```
gunicorn manage:app 
```


The help command is used to provide information about other commands in your database

## HELP Command
```
python manage.py --help
```
