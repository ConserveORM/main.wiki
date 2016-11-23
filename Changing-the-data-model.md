Changing the data model is easy with Conserve.
It's done in three very simple steps:
 
1. Create a new PersistenceManager.
2. Call updateSchema() with the class you want to update.
3. Close the PersistenceManager.

These are the changes to classes you can realise in the database using updateSchema():

1. Add or remove a column.
2. Rename a column.
3. Change column type. 
4. Add or remove a superclass or interface.
5. Add or remove a subclass.
6. Move a column from one class to one of its subclasses, superclasses, or implemented interfaces.
7. Move a class from one superclass to another.


In the case of changing a column type, data will be preserved if the new type is 'larger' than the old type and otherwise compatible. For example, if you convert a column from int to long, the data will be preserved. If you go the other way, the column contents will be erased. The same goes for incompatible types: going from int to double or double to int results in the column contents being cleared.

You can only make one change at the time. For example, if you try to rename two columns at once the result is undefined.

This is what the code would look like:

    PersistenceManager pm = new PersistenceManager(driver, db, login, pw);  
    pm.updateSchema(MyUpdatedThing.class);  
    pm.close();

It is advisable that no other process reads or writes the class in question while it is being updated.