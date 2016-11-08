# overview

this framework using orm in sqlalchemy library, its ease to use.

#### how to import to another module
```
from app.core.libs.db import db_query
```
#### select db

using this function to select db
```
query = db_query()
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