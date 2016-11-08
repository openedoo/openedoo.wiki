# overview

this framework using orm in sqlalchemy library, its ease to use.

#### how to import to another module
```
from app.core.libs.db import db_query
```
#### select db

using this function to select db
```
db_query.select(tables,coloumn_filtering,column_filter=value)
```
its equivalent with query
```
select * from tables where coloum = value
```
for example
```
db_query.select(users,user_id,column_filter=1
```