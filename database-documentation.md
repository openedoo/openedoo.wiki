# overview

this framework using orm in sqlalchemy library, its ease to use. how to config database in openedoo just edit file config.json and replace with your mysql/sqlite db configuration
```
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

#### how to add new table in database

open file openedoo/core/libs/db/db_tables.py

insert manually in this code for example

```
class od_users(Base):
	__tablename__ = 'od_user'
	user_id = Column(Integer,primary_key=True,autoincrement=True)
	username = Column(String(16), unique=True)
	password = Column(Text())
	access_token = Column(Text())
	public_key = Column(Text())
	private_key = Column(Text())
	status = Column(Integer)
	role = Column(String(64))
	created = Column(DateTime())
	last_login = Column(DateTime())
	user_profile = Column(Text())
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
table1 = query.select(tables,coloumn_filtering,column_filter=value)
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
