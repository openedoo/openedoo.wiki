Management Command Line Openedoo
====================

## Create Module
```
python manage.py create "module_name"
```
will be auto generate module "module_name"

## Migrating Database

Openedoo using alembic for management database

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

#### Help db command
```
python manage.py db --help
```

## Runserver 
#### Default Runserver on port 5000
```
python manage.py runserver
```
#### Run with gunicorn
```
gunicorn manage:app 
```

## HELP Command
```
python manage.py --help
```
