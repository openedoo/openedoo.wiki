Management Command Line Openedoo
====================

## #Help

``` 
python manage.py --help
```
will appear

```
usage: manage.py [-h] {shell,run,db,module,runserver,test} ...

positional arguments:
  {shell,run,db,module,runserver,test}
    shell               Runs a Python shell inside Flask application context.
    run                 run server with wekezeug
    db                  Perform database migrations
    module              Manage application modules

    runserver           Runs the Flask development server i.e. app.run()
    test                unit_testing

optional arguments:
  -h, --help            show this help message and exit
```

## #Module
Check module command line
```
python manage.py module --help
```
will appear
```
usage: Manage application modules

Manage application modules

positional arguments:
  {available,create,update,remove,installed,install}
    available           Check Module Available
    create              Create your app module

    update
    remove              Delete your app module
    installed           print all modul has installed
    install             Install module from your git

optional arguments:
  -h, --help            show this help message and exit
```

### Check Official Module Available 
```
python manage.py module available
```
this command will check module available on github repository of openedoo ([https://github.com/openedoo/](https://github.com/openedoo/))

### Check Module Installed
this command will check module installed on on our project 
```
python manage.py module installed
```
### Create Module
this command to generate new module, if you need costumize module with your code use this command to add your own module.

```
python manage.py moduel create -n "module_name"
```
will be auto generate module "module_name" on modules/{module_name} and auto generate ".git" (git init)

#### Create Module and Auto remote git
```
python manage.py module create -n {module_name} --remote {git_url}
```
full command of create module
```
python manage.py module create --help
```
will be appear
```
usage: Manage application modules create [-h] -n NAME [-r REMOTE_GIT]

Create your app module

optional arguments:
  -h, --help            show this help message and exit
  -n NAME, --name NAME  module name
  -r REMOTE_GIT, --remote REMOTE_GIT
                        remote git url
```
### Update Module
we can update module from command line if there is a updates to module
```
python manage.py module update -n {module_name}
```

### Remove Module
```
python manage.py module remove {module_name}
```

## Database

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
python manage.py runs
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
