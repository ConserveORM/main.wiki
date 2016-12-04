Conserve uses the `java.util.logging` framework and the named logger "org.conserve".
You can access this logger like this:  
`Logger logger = Logger.getLogger("org.conserve");`

If you want a log of the SQL statements Conserve sends to the database, set the log level to `FINE`:  

`logger.setLevel(Level.FINE);`

This functionality is only available on some database engines, namely:  
* HSQLDB
* H2
* MySQL
* PostgreSQL

Other database engines will log the name of the function that made the SQL call and the time of the call, but not the actual SQL statement contents.