## Openedoo

> **Openedoo** is open source platform for education. we hope **openedoo** can be future educational platform based on community. Based on flask python with simple structure. Lightweight API and integrated feature like online based test, presention student, etc 

### IMPORTANT

please install python-dev,libmysqlclient-dev with your package manager

```
python-dev
libmysqlclient-dev
```

### Documentations
* [Database Documentations](https://github.com/openedoo/openedoo/wiki/Database)
* [Management Command Line](https://github.com/openedoo/openedoo/wiki/Management-Command-Line)
* [CRUD with Openedoo](https://github.com/openedoo/openedoo/wiki/Module-Member)

### How to Use

```bash
git clone https://github.com/openedoo/openedoo
pip install -r requirements.txt
```

### Migrate Database

```bash
python manage.py db init
python manage.py db migrate
python manage.py db upgrade
python manage.py --help
```

### Create New Module

```bash
python manage.py create "module_name"
```

### Runserver

```bash
python manage.py runserver
```

### install modul

```
python manage.py module install (url)
```
example

```
python manage.py module install https://github.com/openedoo/module_hello
```