If you already have a sqlite database file just **drag and drop** into the app bundle. 
```
let dbName = "app_test_database"
let database = try! SQLitePool.manager().initialize(database: dbName, withExtension: "db", createIfNotExists: false)
```

Let's say, you want to create database file on fly 
```
let dbName = "app_test_database"
let database = try! SQLitePool.manager().initialize(database: dbName, withExtension: "db", createIfNotExists: true)
let q = "CREATE TABLE IF NOT EXISTS COMPANY(ID INT PRIMARY KEY NOT NULL,NAME TEXT NOT NULL, AGE INT NOT NULL,ADDRESS CHAR(50), SALARY REAL)"
let ret = try! database.query(sqlStatement: q)
```

This will give you SQLite instance to work with, every instance of the database is added to **SQLitePool** 

You can add/create database as much as you like, everything is added to **SQLitePool** 

This is how you can get a database from **SQLitePool**

```let db = SQLitePool.getInstanceFor(database: "app_test_database.db")```


