Sometimes you want to change the name of a property, add a property, remove a property, or change the data type of a property. Or you might want to change the inheritance structure of an object, for example add or remove interfaces or changing the superclass. We call this _changing the data model_.

### How to change the datamodel
Changing the data model is easy with Conserve.
It's done in three very simple steps:
 
1. Create a new PersistenceManager.
2. Call updateSchema() with the class you want to update.
3. Close the PersistenceManager.

This is what the code would look like:
```java
    PersistenceManager pm = new PersistenceManager(driver, db, login, pw);  
    pm.updateSchema(MyUpdatedThing.class);  
    pm.close();
```
It is advisable that no other process reads or writes the class in question while it is being updated.  

### What kind of changes can you make?
These are the changes to classes you can realise in the database using updateSchema():

- Add or remove a column/property.
- Rename a column/property.
- Change column/property type. 
- Add or remove a superclass or interface.
- Add or remove a subclass.
- Move a column/property from one class to one of its subclasses, superclasses, or implemented interfaces.
- Move a class from one superclass to another.
- Change the size of a String column/property. 

### Caveats
In the case of changing a column type, data will be preserved if the new type is 'larger' than the old type and otherwise compatible. For example, if you convert a column from int to long, the data will be preserved. If you go the other way, the column contents will be erased. The same goes for incompatible types: going from int to double or vice versa results in the column contents being cleared.

You can only make one change at the time. For example, if you try to rename two columns at once the result is undefined.

If you want to make than one change, split your changes up into steps, then carry out the schema update for each step.