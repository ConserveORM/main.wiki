##  Introduction 

This tutorial covers the more complicated use-cases not [covered in the tutorial](//github.com/ConserveORM/main/wiki/Tutorial). It is recommended that you complete the basic tutorial first.

## Forcing refresh of existing objects
Sometimes you want to get the latest copy of an object from the database. Conserve's instance consistency feature means that if you simply execute a new search for the object, you'll get the copy stored in memory. If you want to make sure you get the latest version in the database, you must use `PersistenceManager.refresh()`. This method takes one object as argument, and returns an updated version the same object.
Thanks to Java's generics you do not need to manually cast the return value.
```java
    List<TextObject>objects 
            = persistTwo.getObjects(TextObject.class, new All());
    TextObject copy = objects.get(0);
    
    //...lots of operations
    
    //get the latest version from the database
    TextObject copy2 = persistTwo.refresh(copy);
```

Note that after this both `copy` and `copy2` will reference the same object. If you do not want to create a new reference, simply do this :
```java
    copy = persistTwo.refresh(copy);
```
or this:  
```java
    persistTwo.refresh(copy);
```
If the object you are refreshing have been deleted, the return value will equal `null`.

## Drop tables:
Warning: If you drop the tables for a class, all objects of that class will be deleted. All objects of its subclasses will be deleted. All objects of all classes that contain references to the deleted class will be deleted.

The `PersistenceManager.dropTable(Class c)` method takes a `Class` as its only argument. When the method completes successfully the tables that make up the given class and all tables that depend on it will have been deleted. This method is extremely powerful and should be used with great care.

## Duplicate database:
`PersistenceManager` offers a convenience method that duplicates a database:
```java
    PersistenceManager.duplicate(PersistenceManager target)
```
This method is called on the source `PersistenceManager`, and takes a target `PersistenceManager` as its only argument. When the method call completes, the target will contain an exact copy of the source.

## Ignored object properties:
Sometimes you do not want Conserve to store a particular property of an object. This can be achieved by using the `Transient` annotation on the accessor of the property you wish to ignore, like this:
```java
    @Transient
    public int getSomeValue()
    {
    	return 42;
    }
```
This tells conserve to ignore the `getSomeValue` accessor and treat it as if it does not exist. This is useful if your class has a property that is derived from other properties, or if using a property's mutator would overwrite another property.

## Custom tablenames:
Conserve generates unique table names from the canonical class name, but if you wish you can override this name by using the `TableName` annotation. The `TableName` annotation is applied to the class, like this:
```java
    @TableName("MyTable")
    public class BarTextObject extends TextObject
    {
     //...
    }

```

Note that whether table name case is preserved and respected is up to the underlying RDBMS, but in general it is safe to assume that case will not be preserved.

## Custom column names:
Conserve generates unique column names from the accessor method name, but if you wish you can override this name by using the `ColumnName` annotation. The `ColumnName` annotation is applied to the accessor method, like this:
```java
    @ColumnName("MyColumn")
    public int getFoo()
    {
     //...
    }
```

Note that whether column name case is preserved and respected is up to the underlying RDBMS, but in general it is safe to assume that case will not be preserved.

## Custom String length:
Some databases have limits on the length of `String` entries. In these cases Conserve selects the largest legal size. If this is not what you desire for practical or performance reasons, use the `MaxLength` annotation on the appropriate accessor method, like this:
```java
    @MaxLength(1024)
    public String getFoo()
    {
    	return "Bar";
    }
```

## Using CLOBs and BLOBs:
Conserve will store byte and character arrays as arrays, but you can choose to have them stored as BLOBs and CLOBs, respectively.
If the underlying RDBMS does not support CLOBs and/or BLOBs Conserve will emulate the functionality seamlessly.

Just apply the `AsClob` or `AsBlob` annotations to an accessor that returns a character array or byte array, respectively:
```java
    @AsClob
    public char[] getBar()
    {
    	return new char[]{'4','2'};
    }

    @AsBlob
    public byte[] getBaz()
    {
    	return new byte[]{42};
    }
```

These annotations are ignored if they are applied to methods that do not return the correct type of array.

## Indices:
Indices are useful for speeding up searches, which is why Conserve allows you to add indices on properties.
```java
    @Indexed("MyIndex")
    public int getFoo()
    {
    	return 42;
    }
```

If you want to add more than one column to the same index, just use the same index name:
```java
    @Indexed("MyIndex")
    public int getFoo()
    {
    	return 42;
    }

    @Indexed("MyIndex")
    public long getTime()
    {
    	return System.currentTimeMillis();
    }
```

Please note that some RDBMSs will truncate strings that are used in indices. 