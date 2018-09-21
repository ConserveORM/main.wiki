Conserve can also be used on Android devices.
You have two options: 

1. Use native Android database via SQLDroid. This is the fastest and most space-efficient as the SQLDroid binary only takes up 49 KB, but you can only use one database connection at a time. There are also some long-standing bugs in SQLDroid you should be aware of, particularly related to columns of type Boolean, Double, or Long.
2. Use the pure java H2 database. This is offers full compatibility with multiple connections accessing the database at the same time, but weighs in at 1.8 MB. 

### Configuration
In your build.gradle file (assuming you're using a standard AndroidStudio project), add these dependencies:
```gradle
     dependencies{
          compile 'com.github.conserveorm:conserve:1.0.2'
          compile 'org.sqldroid:sqldroid:1.0.3'
     }
```
Or if you're using H2:  
```gradle
    dependencies{
          compile 'com.github.conserveorm:conserve:1.0.2'
          compile group: 'com.h2database', name: 'h2', version:'[1.4,)'
    }
```
That's all the setup you'll need.


### Examples
Now you can create a database connection with this code:  
```java     
     PersistenceManager pm 
               = new PersistenceManager("org.sqldroid.SQLDroidDriver",
                 "jdbc:sqldroid:/data/data/" + getPackageName() + "/mydata.db",
                 null,null);
```
Or if you're using H2:
```java
     PersistenceManager pm 
               = new PersistenceManager("org.h2.Driver",
                 "jdbc:h2:/data/data/" + getPackageName() + "/mydata.db",
                 null,null);
```
The last two parameters are username and password, you don't need them on an embedded database, which is why they are null.

That's it! Don't forget to call `pm.close();` when you're done with your connection or when the app closes.

If you're using the H2 driver you can also easily connect to a database server via the internet, as long as your app has the proper permissions. 
