# overview

this framework using orm in sqlalchemy library, its ease to use. how to config database in openedoo just edit file config.json and replace with your mysql/sqlite db configuration
```json
    "db":
        {
            "db_engine": "mysql",
            "db_id": "",
            "db_password" : "",
            "db_host" : "localhost",
            "db_port" : "3306",
            "db_name" : ""
        }
```

Example database implementation : 
[Module Member (https://github.com/openedoo/module_member)](https://github.com/openedoo/module_member/blob/master/database.py)

#### how to add new table in database

open file database.py in your module

insert manually in this code for example

```
class od_users(db.Model):
	__tablename__ = '{db_prefix}_user'.format(db_prefix=database_prefix)
	user_id = db.Column(db.Integer,primary_key=True,autoincrement=True)
	username = db.Column(db.String(16), unique=True)
	password = db.Column(db.Text())
	access_token = db.Column(db.Text())
	public_key = db.Column(db.Text())
	private_key = db.Column(db.Text())
	status = db.Column(db.Integer)
	role = db.Column(db.String(64))
	created = db.Column(db.DateTime())
	last_login = db.Column(db.DateTime())
	user_profile = db.Column(db.Text())
	def __init__(self,username,password,access_token,public_key,private_key,status,role,created,last_login,user_profile):
		self.username = username
		self.password = password
		self.access_token = access_token
		self.public_key = public_key
		self.private_key = private_key
		self.status = status
		self.role = role
		self.created = created
		self.last_login = last_login
		self.user_profile = user_profile
```
check in openedoo/tables.py 
##### add this line
```
from modules.{module_name} import database
```
after that, please migrate your database with this command line

```
python manage.py db init
python manage.py db migrate
python manage.py db upgrade
```
#### how to import to another module
```
from openedoo.core.libs.db import db_query
query = db_query()
```
#### select db

using this function to select db
```
query.select(tables,coloumn_filtering,column_filter=value)
```
its equivalent with query
```
select * from tables where coloum = value
```
for example
```
query = query()
print query.select_db("asd","asd",value=12)
```

#### insert table

using this function to insert table
```
data = od_users(
            username=username,
            password=password_hash,
            access_token= access_token,
            public_key= public_key,
            private_key=private_key,
            status=0,
            role=1,
            created=now,
            last_login=now,
            user_profile=str(user_profile_json)
        )
```


#### delete

```
query.delete_db(tables=od_users, data=user_id)
```

#### update

```
query.update_db(tables=od_users,column=od_users.access_token,value_column=access_token,dict_update={'name_column':'value_columng'})
```