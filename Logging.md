Conserve uses the `java.util.logging` framework and the named logger "com.github.conserveorm".  
Using this framework you can get logs written to console or a file.

If you're not familiar with the Java logging framework, it is recommended to [hava a look at this excellent tutorial.](http://www.vogella.com/tutorials/Logging/article.html)
### Examples
You can access Conserve's logger like this:  
```java
    Logger logger = Logger.getLogger("com.github.conserveorm");
```
or, alteratively, if you want to ensure yourself against future name changes:  
```java
    Logger logger = Logger.getLogger(Defaults.LOGGER_NAME);
```

If you want a log of the SQL statements Conserve sends to the database, set the log level to `FINE`:  

```java
   logger.setLevel(Level.FINE);
```

This is only fully functional on some database engines, namely:  
* HSQLDB
* H2
* MySQL
* PostgreSQL

Other database engines will log the name of the function that made the SQL call and the time of the call, but not the actual SQL statement contents.