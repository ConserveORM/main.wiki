### What are identity columns?
Identity columns are columns/properties that uniquely identify an object.

As you know, Conserve tracks your objects and when you save an object that you have previously saved or loaded using Conserve, it will not create a copy of the object but rather update the existing database entry.

This means that in order to update an object, you must first search for it and load it using one of the ```getObjects(...)``` methods, then alter it, and finally save it using ```saveObject(...)```

Sometimes that's not what you want. Sometimes you want to create a new object and use it to update an existing object in the database without having to load the object first. 

To do this, use identity columns.

### How do I make a property an identity column?
By adding the ```@Id``` annotation to the accessor. For example, like this:
```Java
@Id
public long myIdentifier()
{
    return myId;
}
```

### Can I have multiple identity columns?
Yes. Simply add the ```@Id``` annotation to several accessors. If you have multiple identity columns, Conserve will match all of them to identify an object. 

### Example
In this example we'll set the monthly pay of employee number 12345 to one million.

The first example shows how it's done using 'normal' Conserve, the second example shows the same operation
using identity columns. 

#### Normal operation
```Java
PersistanceManager pm = new PersistanceManager(...);
Employee searchObject = new Employee();
searchObject.setEmployeeId(12345);
Employee empl = pm.getObjects(searchObject).get(0);
empl.setMonthlyPay(10000000);
pm.saveObject(empl);
```
#### With identity column
In this example we'll assume that the ```Employee.getEmployeeId()``` method is annotated with ```@Id```.

```Java
Employee updated = new Employee();
updated.setEmployeeId(12345);
updated.setMonthlyPay(10000000);
PersistanceManager pm = new PersistanceManager(...);
pm.saveObject(updated);
```

As you can see, this is cleaner and easier to read if one knows that ```EmployeeId``` is an identity column.  
The caveat is that it's up to you to make sure that identity columns really are unique. 
You can not use identity columns to erase properties of existing objects, any ```null``` properties of ```updated``` in the example above are ignored. 


